

## 所有三月航班

| 日期 | 航班号 | 左 | 右 | 延迟(分钟) |
|---|---|---|---|---|
| 14MAR2000 | 271 | CDG | | |
| 16MAR2000 | 622 | FRA | | |
| | 132 | YYZ | | |
| 22MAR2000 | 183 | WAS | | |
| 11MAR2000 | 290 | WAS | | |
| 27MAR2000 | 982 | DFW | | |
| 29MAR2000 | 829 | WAS | | |
| 11MAR2000 | 202 | ORD | | |
| 08MAR2000 | 182 | YYZ | | |
| 17MAR2000 | 182 | YYZ | | |
| 03MAR2000 | 416 | WAS | | |
| 25MAR2000 | 872 | LAX | | |
| 09MAR2000 | 821 | LHR | LHR | -10 |
| 25MAR2000 | 829 | WAS | WAS | -10 |
| 02MAR2000 | 387 | CPH | CPH | -10 |
| 10MAR2000 | 523 | ORD | ORD | -10 |
| 07MAR2000 | 523 | ORD | ORD | -10 |
| 18MAR2000 | 219 | LHR | LHR | -10 |
| 14MAR2000 | 829 | WAS | WAS | -10 |
| 27MAR2000 | 182 | YYZ | YYZ | -9 |

输出的前 12 行显示来自 Sasuser.Marchflights（左表）且在 Sasuser.Flightdelays 中没有匹配行的行。因此，在这 12 行中，最后 2 列设置为缺失值。

注意：通过使用右外连接，并将 Sasuser.Marchflights 指定为右（第二）表，也可以生成相同的结果。

## 使用外连接样式语法创建内连接

如果要为所有连接使用一致的语法，可以使用与外连接相同的语法样式来编写内连接。

内连接 SELECT 语句的一般形式（备用语法）：

```
SELECT column-1|...,column-n>
FROM table-1 | view-1
INNER JOIN
table-2 | view-2
ON join-condition(s)
<other clauses>;
```

其中 INNER JOIN 是关键字。

ON 指定连接条件，即指定表连接所依据的列或列的表达式。

<其他子句> 指可选的 PROC SQL 子句。

注意：使用此语法的内连接一次只能对两个表或视图进行操作。当内连接使用前面介绍的语法时，一次最多可组合 256 个表或视图。内联视图将在本章后面介绍。

## 比较 SQL 连接和 DATA 步骤匹配合并

### 概述

您应该熟悉使用 DATA 步骤合并数据集。DATA 步骤匹配合并和 PROC SQL 连接可以产生相同的结果。但是，这两种技术之间存在重要差异。例如，连接不需要先对数据进行排序；DATA 步骤匹配合并要求数据已排序。

在以下情况下比较 SQL 连接和 DATA 步骤匹配合并的使用：

- 当所选变量（列）的所有值都匹配时
- 当所选变量（列）的只有部分值匹配时

## 当所有值都匹配时

当 BY 变量的所有值都匹配时，可以使用 PROC SQL 内连接来生成与 DATA 步骤匹配合并相同的结果。

假设您要合并下面所示的表 One 和 Two。

### One

| X | A |
|---|---|
| 1 | a |
| 2 | b |
| 3 | c |

### Two

| X | B |
|---|---|
| 1 | x |
| 2 | y |
| 3 | z |

这两个表都有公共列 X，且每行中 X 的所有值在两个表之间都匹配。两个表均已按 X 排序。

下面的 DATA 步骤匹配合并（后跟 PROC PRINT 步骤）和 PROC SQL 内连接生成相同的报告。

```
DATA Step Match-Merge                PROC SQL Inner Join
data merged;                         proc sql;
merge one two;                       title 'Table Merged';
by x; run;                           select one.x, a, b
                                     from one, two
                                     where one.x = two.x
                                     order by x;
proc print data=merged noobs;
title 'Table Merged';
run;
```

### One

| X | A |
|---|---|
| 1 | a |
| 2 | b |
| 3 | c |

### Two

| X | B |
|---|---|
| 1 | x |
| 2 | y |
| 3 | z |

| X | A | B |
|---|---|---|
| 1 | a | x |
| 2 | b | y |
| 3 | c | z |

注意：DATA 步骤匹配合并创建一个数据集，而此处所示的 PROC SQL 内连接仅创建报告作为输出。要使这两个程序完全相同，可以重写 PROC SQL 内连接以创建表。

有关使用 PROC SQL 创建表的详细信息，请参见第 175 页中的“使用 PROC SQL 创建和管理表”。

注意：如果输出中行的顺序无关紧要，可以从 PROC SQL 连接中删除 ORDER BY 子句。如果没有 ORDER BY 子句，此连接效率更高，因为 PROC SQL 不需要对数据进行第二次遍历。

## 当只有部分值匹配时

当 BY 变量的只有部分值匹配时，可以使用 PROC SQL 全外连接来生成与 DATA 步骤匹配合并相同的结果。但是，与 DATA 步骤匹配合并不同，PROC SQL 外连接默认不会覆盖两个公共列。要覆盖公共列，必须在 PROC SQL 全外连接中使用 COALESCE 函数。

注意：COALESCE 函数也可用于内连接运算符。

考虑在不使用 COALESCE 函数的情况下使用 PROC SQL 全外连接时会发生什么。假设您要合并表 Three 和 Four。这两个表都有公共列 X，但大多数 X 值在表之间不匹配。两个表均已按 X 排序。下面的 DATA 步骤匹配合并（后跟 PROC PRINT 步骤）和 PROC SQL 外连接合并这些表，但不会生成相同的输出。COALESCE 函数也可用于内连接运算符。

| DATA 步骤匹配合并 | PROC SQL 全外连接 |
| :--- | :--- |
| data merged;
   merge three four;
   by x;
run;
proc print data=merged noobs;
   title 'Table Merged';
run; | proc sql;
   title 'Table Merged';
   select three.x, a, b
      from three
      full join
      four
      on three.x = four.x
      order by x; |

### Three

| X | A |
|---|---|
| 1 | a |
| 2 | b |
| 4 | d |

### Four

| X | B |
|---|---|
| 2 | x |
| 3 | y |
| 5 | v |

### DATA 步骤匹配合并输出

#### 合并的表

| X | A | B |
|---|---|---|
| 1 | a | |
| 2 | b | x |
| 3 | | y |
| 4 | d | |
| 5 | | v |

### PROC SQL 全外连接输出

#### 合并的表

| X | A | B |
|---|---|---|
| | | y |
| | | v |
| 1 | a | |
| 2 | b | x |
| 4 | d | |

DATA 步骤匹配合并会自动覆盖公共列 X。PROC SQL 外连接仅从其中一个表（表 Three）中选择 X 的值，因此表 Four 中的 X 值不会包含在 PROC SQL 输出中。但是，PROC SQL 外连接默认无法覆盖列。上述粗体值是两个合并表中不同的值。

考虑如何在 PROC SQL 外连接中使用 COALESCE 函数来覆盖公共列。

## 当只有部分值匹配时：使用 COALESCE 函数

当将 COALESCE 函数添加到 PROC SQL 外连接的 SELECT 子句中时，PROC SQL 外连接可以生成与 DATA 步骤匹配合并相同的结果。

基本 SELECT 子句中 COALESCE 函数的一般形式：
SELECT COALESCE (column-1<,...,column-n>)
其中
column-1 到 column-n
是要覆盖的两个或多个列的名称。COALESCE 函数要求所有参数具有相同的数据类型。

COALESCE 函数通过以下方式覆盖指定列：

- 按列列出的顺序检查每个列的值
- 返回第一个 SAS 非缺失值。

注意：如果所有返回值都是缺失值，COALESCE 返回缺失值。

将 COALESCE 函数添加到前面的 PROC SQL 全外连接后，DATA 步骤匹配合并（带 PROC PRINT 步骤）和 PROC SQL 全外连接将以相同的方式合并行。下面显示了两个程序、表和输出。

| DATA 步骤匹配合并 | PROC SQL 全外连接 |
| :--- | :--- |
| data merged; | proc sql; |
| merge three four; | title 'Table Merged'; |
| by x; | select coalesce(three.x, four.x) |
| run; | as X, a, b |
| proc print data=merged noobs; | from three, a, b |
| title 'Table Merged'; | full join |
| run; | four |
| | on three.x = four.x; |

### Three

| X | A |
|---|---|
| 1 | a |
| 2 | b |
| 4 | d |

### Four

| X | B |
|---|---|
| 2 | x |
| 3 | y |
| 5 | v |

### 合并的表

| X | A | B |
|---|---|---|
| 1 | a | |
| 2 | b | x |
| 3 | | y |
| 4 | d | |
| 5 | | v |

## 了解 PROC SQL 连接的优势

DATA 步骤匹配合并和 PROC SQL 连接都有优点和缺点。以下是 PROC SQL 连接的一些主要优点。

