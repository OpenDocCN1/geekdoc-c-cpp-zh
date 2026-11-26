

## 处理唯一行与重复行

When processing a set operation that displays *only unique rows* (a set operation that contains the set operator EXCEPT, INTERSECT, or UNION), PROC SQL makes *two passes* through the data, by default:

- 1. PROC SQL eliminates duplicate (nonunique) rows in the tables.
- 2. PROC SQL selects the rows that meet the criteria and, where requested, overlays columns.

For set operations that display *both unique and duplicate rows*, only *one pass* through the data (step 2 above) is required.

## 合并和覆盖列

You can use a set operation to combine tables that have different numbers of columns and rows or that have columns in a different order.

Three of the four set operators (EXCEPT, INTERSECT, and UNION) combine columns by overlaying them. (The set operator OUTER UNION does not overlay columns.)

By default, the set operators EXCEPT, INTERSECT, and UNION overlay columns based on the relative *position* of the columns in the SELECT clause. Column names are ignored. You control how PROC SQL maps columns in one table to columns in another table by specifying the columns in the appropriate order in the SELECT clause. The first column specified in the first query's SELECT clause and the first column specified in the second query's SELECT clause are overlaid, and so on.

When columns are overlaid, PROC SQL uses the column name from the first table (the table referenced in the first query). If there is no column name in the first table, the column name from the second table is used. When the SELECT clause contains an asterisk (*) instead of a list of column names, the set operation combines the tables (and, if applicable, overlays columns) based on the positions of the columns in the tables.

For example, the following set operation uses the set operator EXCEPT, so columns are overlaid. The SELECT clause in each query uses an asterisk (*), so the columns are overlaid based on their positions in the tables. The first column in table *One (X)* is overlaid on the first column in table *Two (X)*, and so on.

```
proc sql;
select *
from one
except
select *
from two;
```

One

| X | A |
|---|---|
| 1 | a |
| 1 | a |
| 1 | b |
| 2 | c |
| 3 | v |
| 4 | e |
| 6 | g |

Two

| X | B |
|---|---|
| 1 | x |
| 2 | y |
| 3 | z |
| 3 | v |
| 5 | w |

| X | A |
|---|---|
| 1 | a |
| 1 | b |
| 2 | c |
| 4 | e |
| 6 | g |

In order to be overlaid, columns in the same relative position in the two SELECT clauses must have the same data type. If they do not, PROC SQL generates a warning message in the SAS log and stops executing. For example, in the tables shown above, if the column One.X had a different data type than column Two.X, the SAS log would display the following error message.

### 表 4.1 SAS 日志

```
ERROR: Column 1 from the first contributor of EXCEPT
is not the same type as its counterpart from the second.
```

## 使用关键字修改结果

To modify the behavior of set operators, you can use either or both of the keywords ALL and CORR immediately following the set operator:

```
proc sql;
select *
from table1
set-operator ALL CORR
select *
from table2;
```

The use of each keyword is described below.

| 关键字 | 操作 | 适用情况 |
| :--- | :--- | :--- |
| ALL | 仅对数据进行一遍遍历，不删除重复行。 | 不在意是否存在重复行。不可能存在重复行。ALL 不能与 OUTER UNION 一起使用。 |
| CORR（或 CORRESPONDING） | 按名称而不是位置比较和覆盖列：与 EXCEPT、INTERSECT 和 UNION 一起使用时，删除两个表中名称不相同的所有列。与 OUTER UNION 一起使用时，覆盖同名列并显示名称不匹配的列而不进行覆盖。如果在 SELECT 子句中为列分配了别名，CORR 将使用别名而不是永久列名。 | 两个表有一些或所有列相同，但列的顺序不同。 |

In the remainder of this chapter, you will learn more about the use of each set operator, with and without the keywords ALL and CORR.

## 使用 EXCEPT 集合运算符

### 概述

The set operator EXCEPT does both of the following:

- selects unique rows from the first table (the table specified in the first query) that are not found in the second table (the table specified in the second query)
- overlays columns.

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_154_0.png)

Consider how EXCEPT works when used alone and with the keywords ALL and CORR.

### 单独使用 EXCEPT 运算符

Suppose you want to display the unique rows in table One that are not found in table Two. The PROC SQL set operation that includes the EXCEPT operator, the tables One and Two, and the output of the set operation are shown below:

```
proc sql;
   select *
   from one
   except
   select *
   from two;
```

| X | A |
|---|---|
| 1 | a |
| 1 | a |
| 1 | b |
| 2 | c |
| 3 | v |
| 4 | e |
| 6 | g |

| X | B |
|---|---|
| 1 | x |
| 2 | y |
| 3 | z |
| 5 | v |
| 5 | w |

| X | A |
|---|---|
| 1 | a |
| 1 | b |
| 2 | c |
| 4 | e |
| 6 | g |

The set operator EXCEPT overlays columns by their position. In this output, the following columns are overlaid:

- the first columns, One.X and Two.X, both of which are numeric
- the second columns, One.A and Two.B, both of which are character.

The column names from table One are used, so the second column of output is named A rather than B.

Consider how PROC SQL selects rows from table One to display in output.

> > In the first pass, PROC SQL eliminates any duplicate rows from the tables. As shown below, there is one duplicate row: in table One, the second row is a duplicate of the first row. All remaining rows in table One are still candidates in PROC SQL's selection process.

```
proc sql;
select *
from one
except
select *
from two;
```

| X | A |
|---|---|
| 1 | a |
| 1 | a |
| 1 | b |
| 2 | c |
| 3 | v |
| 4 | e |
| 6 | g |

| X | B |
|---|---|
| 1 | x |
| 2 | y |
| 3 | z |
| 3 | v |
| 5 | w |

In the second pass, PROC SQL identifies any rows in table One for which there is a matching row in table Two and eliminates them. There is one matching row in the two tables, as shown below, which is eliminated.

```
proc sql;
select *
from one
except
select *
from two;
```

| X | A |
|---|---|
| 1 | a |
| 1 | b |
| 2 | c |
| 3 | v |
| 4 | e |
| 6 | g |

| X | B |
|---|---|
| 1 | x |
| 2 | y |
| 3 | z |
| 3 | v |
| 5 | w |

The five remaining rows in table One, the unique rows, are displayed in the output.

| X | A |
|---|---|
| 1 | a |
| 1 | b |
| 2 | c |
| 4 | e |
| 6 | g |

### 将关键字 ALL 与 EXCEPT 运算符一起使用

To select all rows in the first table (both unique and duplicate) that do not have a matching row in the second table, add the keyword ALL after the EXCEPT set operator. The modified PROC SQL set operation, the tables One and Two, and the output are shown below:

```
proc sql;
select *
from one
except all
select *
from two;
```

| X | A |
|---|---|
| 1 | a |
| 1 | a |
| 1 | b |
| 2 | c |
| 3 | v |
| 4 | e |
| 6 | g |

| X | B |
|---|---|
| 1 | x |
| 2 | y |
| 3 | z |
| 3 | v |
| 5 | w |

| X | A |
|---|---|
| 1 | a |
| 1 | a |
| 1 | b |
| 2 | c |
| 4 | e |
| 6 | g |

The output now contains six rows. PROC SQL has again eliminated the one row in table One (the fifth row) that has a matching row in table Two (the fourth row). Remember that when the keyword ALL is used with the EXCEPT operator, PROC SQL does not make an extra pass through the data to remove duplicate rows within table One. Therefore, the second row in table One, which is a duplicate of the first row, is now included in the output.

### 将关键字 CORR 与 EXCEPT 运算符一起使用

To display both of the following, add the keyword CORR after the set operator.

- only columns that have the same name
- all unique rows in the first table that do not appear in the second table.

The modified PROC SQL set operation, the tables One and Two, and the output are shown below:

