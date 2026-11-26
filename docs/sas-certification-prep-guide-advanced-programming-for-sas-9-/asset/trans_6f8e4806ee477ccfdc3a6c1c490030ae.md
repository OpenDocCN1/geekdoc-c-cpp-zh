

```sql
d. proc sql;
create table work.names;
set (FullName char(25), Age num);
```

正确答案：a

CREATE TABLE 语句可以包含列规范以创建空表。整个列规范组必须用一组括号括起来。必须列出每个列的名称、数据类型，以及（对于字符列）长度。长度以括号中的整数指定。多个列规范必须用逗号分隔。

## 第 6 章：使用 PROC SQL 创建和管理索引

- 1. 下列哪项将在 Sasuser.Staffmaster 表的 EmpID 列上创建索引？

```sql
a. proc sql;
create simple index(empid)
on sasuser.staffmaster;
```

```sql
b. proc sql;
create empid index
on sasuser.staffmaster(empid);
```

```sql
c. proc sql;
create simple index
on empid from sasuser.staffmaster;
```

```sql
d. proc sql;
create index empid
on sasuser.staffmaster(empid);
```

正确答案：d

上述索引基于单个列，因此是简单索引。在 CREATE INDEX 语句中，在关键字 CREATE INDEX 之后指定索引名称。不需要包含键来指定这是一个简单索引。键列的名称在表名后的括号中指定。简单索引的名称必须与键列的名称相同。

- 2. 必须在 CREATE INDEX 语句的索引定义中添加哪个关键字，以确保键列不存在重复值？

- a. KEY
- b. UNIQUE
- c. NODUPS
- d. NODUPKEY

正确答案：b

要创建唯一索引，UNIQUE 关键字被添加到 CREATE INDEX 语句中，位于关键字 CREATE 和 INDEX 之间。

- 3. 下列哪项将为 Sasuser.Flightdelays 表创建复合索引？（Sasuser.Flightdelays 包含以下列：Date、FlightNumber、Origin、Destination、DelayCategory、DestinationType、DayOfWeek 和 Delay。）

```sql
a. proc sql;
   create index destination
   on sasuser.flightdelays(destination);
```

```sql
b. proc sql;
   create composite index places
   on sasuser.flightdelays (flightnumber,
   destination);
```

```sql
c. proc sql;
   create index on flightnumber,destination
   from sasuser.flightdelays (places);
```

```sql
d. proc sql;
   create index places
   on sasuser.flightdelays (flightnumber,
   destination);
```

正确答案：d

复合索引基于两个或多个列。在 CREATE INDEX 语句中，在关键字 CREATE INDEX 之后指定索引名称。不需要包含关键字来指定这是一个复合索引。键列的名称在表名后的括号中指定。复合索引的名称不能与表中任何列的名称相同。

- 4. 下列哪项将向 SAS 日志写入一条消息，显示 PROC SQL 是否使用了索引？

```sql
a. options msglevel=i;
   proc sql;
   select *
   from sasuser.internationalflights
   where date between '01mar2000'd
   and '07mar2000'd;
```

```sql
b. options index=yes;
   proc sql;
   select *
   from sasuser.internationalflights
   where date between '01mar2000'd
   and '07mar2000'd;
```

```sql
c. proc sql;
   select * (idxwhere=yes)
   from sasuser.internationalflights
   where date between '01mar2000'd
   and '07mar2000'd;
```

```sql
d. proc sql;
   select * (msglevel=i)
   from sasuser.internationalflights
   where date between '01mar2000'd
   and '07mar2000'd;
```

正确答案：a。

指定 MSGLEVEL=I 选项会导致有关索引使用的信息性消息写入 SAS 日志。

- 5. 下列哪项将从表中删除（删除）一个索引？

- a. proc sql;
   drop composite index flights
   from sasuser.marchflights;
- b. proc sql;
   delete index flights
   on sasuser.staffmaster(flightnumber, date);
- c. proc sql;
   drop index flights
   from sasuser.marchflights;
- d. proc sql;
   delete index
   on sasuser.marchflights(flightnumber,
   flightdate);

正确答案：c。

DROP INDEX 语句从表中删除一个或多个指定的索引。在关键字 DROP INDEX 之后指定要删除的每个索引的名称。表名在关键字 FROM 之后指定。索引类型和索引列的名称在语句中未指定。

- 6. 下列哪条语句将显示为表定义的所有索引？

- a. DESCRIBE INDEX
- b. DESCRIBE TABLE
- c. SELECT
- d. IDXNAME

正确答案：b。

DESCRIBE TABLE 语句列出您指定的一个或多个表的所有索引，以及有关表的其他信息。

- 7. 指定数据集选项 IDXWHERE=YES 的目的是什么？

- a. 它强制 SAS 使用最佳可用索引来处理 WHERE 表达式。
- b. 它从 WHERE 子句中的表达式创建索引。
- c. 它将有关索引使用的消息写入 SAS 日志。
- d. 它阻止 SAS 使用任何索引。

正确答案：a

IDXWHERE=YES 数据集选项告诉 SAS 使用最佳可用索引，即使该索引无法优化性能。

- 8. 关于使用索引，下列哪项是错误的？

- a. 等值连接可以在不进行内部排序的情况下执行。
- b. 索引可快速访问小型数据子集。
- c. 索引只能为数值列创建。
- d. 索引可以强制唯一性。

正确答案：c

索引可以在字符列或数值列上创建。

- 9. 在以下哪种情况下，使用索引不太可能优化 PROC SQL 查询？

- a. 查询包含引用键列的 IN 子查询。
- b. 键列指定在 WHERE 子句表达式中，该表达式包含比较运算符、TRIM 或 SUBSTR 函数、CONTAINS 运算符或 LIKE 运算符。
- c. 查询是等值连接，并且连接表达式中的所有列在被连接的表之一中都已编入索引。
- d. 键列仅在 SELECT 子句中指定。

正确答案：d

使用索引将优化特定类的 PROC SQL 查询。键列仅在 SELECT 子句中指定的查询不是这些查询之一。

- 10. 关于 IDXNAME= 数据集选项，下列哪项是错误的？

- a. 指定的索引必须存在。
- b. 指定的索引必须合适，即至少其第一个或唯一列必须与 WHERE 表达式中的条件匹配。
- c. 该选项允许您在表上创建和命名索引。
- d. 该选项指示 SAS 使用您指定的索引。

正确答案：c

IDXNAME= 数据集选项指示 PROC SQL 使用您指定的索引。指定的索引必须存在，并且必须合适，即至少其第一个或唯一列必须与 WHERE 表达式中的条件匹配。

- 1. 关于 PROC SQL 视图，下列哪项陈述是错误的？

- a. 视图不能用于连接。
- b. 视图访问最新的基础数据。
- c. 视图遵循与表相同的命名约定。
- d. 视图可以在 SAS 程序中用作实际 SAS 数据文件的替代。

正确答案：a

PROC SQL 视图访问最新的基础数据，并可以与表或其他视图连接。此外，PROC SQL 视图可以
- 在 SAS 程序中用作实际 SAS 数据文件的替代
- 从一个或多个表、PROC SQL 视图或 DATA 步骤视图派生。

- 2. 下列哪项陈述描述了使用 PROC SQL 视图的优势？

- a. 视图通常节省空间，因为与其访问的数据相比，视图通常非常小。
- b. 视图防止用户不断提交查询以省略不需要的列或行。
- c. 视图向用户隐藏复杂的连接或查询。
- d. 以上全部

正确答案：d

PROC SQL 视图很有用，因为它们
- 通常节省空间（与其访问的数据相比，视图通常非常小）
- 防止用户不断提交查询以省略不需要的列或行
- 向用户隐藏复杂的连接或查询。

此外，PROC SQL 视图
- 确保输入数据集始终是最新的，因为数据在执行时从表中派生
- 可以用于向用户屏蔽敏感或机密列，同时允许相同的用户查看同一表中的其他列。

- 3. 哪个 PROC SQL 步骤创建查询 Sasuser.Payrollmaster 表的视图？

- a. proc sql;
   insert into sasuser.newview
   select * from sasuser.payrollmaster;
- b. proc sql;
   create sasuser.newview as
   select * from sasuser.payrollmaster;
- c. proc sql;
   create view sasuser.newview as
   select * from sasuser.payrollmaster;

