

## 纽约员工平均年龄

| JobCode | Employees | AvgAge |
|---|---|---|
| BCK | 7 | 48.0 |
| FA1 | 7 | 45.1 |
| FA2 | 9 | 48.7 |
| FA3 | 4 | 50.8 |
| ME1 | 5 | 44.0 |
| ME2 | 9 | 52.1 |
| ME3 | 2 | 52.0 |
| NA1 | 1 | 42.0 |
| NA2 | 1 | 52.0 |
| PT1 | 5 | 43.8 |
| PT2 | 5 | 58.0 |
| PT3 | 2 | 65.0 |
| SCP | 6 | 48.5 |
| TA1 | 5 | 47.6 |
| TA2 | 12 | 47.1 |

## 使用外部连接

### 外部连接类型介绍

外部连接会根据指定的匹配条件（也称为连接条件）合并并显示跨表匹配的所有行，以及部分或全部不匹配的行。你可以将外部连接视为内连接的增强：外部连接返回内连接生成的所有行，再加上额外的（不匹配）行。

| 外部连接类型 | 输出 |
|---|---|
| 左 | 所有匹配行，加上 FROM 子句中指定的第一个表（左表）中的不匹配行 |
| 右 | 所有匹配行，加上 FROM 子句中指定的第二个表（右表）中的不匹配行 |
| 全 | 所有匹配行，加上两个表中的不匹配行 |

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_113_0.png)

外部连接的语法如下。

```
General form, SELECT statement for outer join:
SELECT column-1|..., column-n
FROM table-1 | view-1
LEFT JOIN | RIGHT JOIN | FULL JOIN
table-2 | view-2
ON join-condition(s)
<other clauses>;
```

其中
LEFT JOIN、RIGHT JOIN、FULL JOIN
是指定外部连接类型的关键字。
ON
指定连接条件，即用于指定表连接所依据的列或列的表达式。
<other clauses>
是指可选的 PROC SQL 子句。

注：要进一步对查询输出中的行进行子集筛选，可以在 ON 子句后跟随 WHERE 子句。WHERE 子句在执行外部连接之前对单个明细行进行子集筛选。然后，ON 子句指定如何选择剩余行以供输出。

注：一次只能对两个表或视图执行外部连接。视图将在本章后面介绍。

考虑每种外部连接的工作原理。

### 使用左外部连接

左外部连接根据指定的匹配条件（连接条件）检索跨表匹配的所有行，以及来自左表（FROM 子句中指定的第一个表）的不匹配行。

假设你使用以下 PROC SQL 左连接来合并两个表 One 和 Two。连接条件在 ON 关键字后面的表达式中给出。下面显示了这两个表和三行输出：

```
proc sql;
   select *
   from one
   left join
   two
   on one.x=two.x;
```

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_115_0.png)

| X | A | X | B |
|---|---|---|---|
| 1 | a | . | . |
| 2 | b | 2 | x |
| 4 | d | . | . |

在输出的每一行中，前两列对应表 One（左表），最后两列对应表 Two（右表）。

因为这是左连接，所以表 One（左表）中的所有行（无论是否匹配）都包含在输出中（前两列）。只有当表 Two（右表）中的行与表 One 中的某行匹配时，才会在输出中显示（最后两列）。

在此示例中，输出的第二行是唯一一行，其中表 One 的行根据 ON 子句中指定的匹配条件（连接条件）与表 Two 的行匹配。在输出的第一行和第三行中，表 One 的行在表 Two 中没有匹配行。

注：在所有三种外部连接（左、右和全）中，结果（合并）行中来自未匹配行的列将设置为缺失值。

要消除任何外部连接中的重复列（在此示例中为 X），如之前使用内连接所示，可以修改 SELECT 子句以列出将显示的特定列。此处，前面查询中的 SELECT 子句已修改为删除重复的 X 列：

```
proc sql;
select one.x, a, b
from one
left join
two
on one.x=two.x;
```

| X | A |
|---|---|
| 1 | a |
| 2 | b |
| 4 | d |

| X | B |
|---|---|
| 2 | x |
| 3 | y |
| 5 | v |

| X | A | B |
|---|---|---|
| 1 | a | |
| 2 | b | x |
| 4 | d | |

### 使用右外部连接

右外部连接根据指定的匹配条件（连接条件）检索跨表匹配的所有行，以及来自右表（FROM 子句中指定的第二个表）的不匹配行。

考虑使用右连接合并上一个示例中使用的两个表时会发生什么。以下 PROC SQL 查询使用右连接根据 ON 子句中指定的连接条件合并 One 和 Two 中的行：

```
proc sql;
select *
from one
right join
two
on one.x=two.x;
```

| X | A |
|---|---|
| 1 | a |
| 2 | b |
| 4 | d |

| X | B |
|---|---|
| 2 | x |
| 3 | y |
| 5 | v |

| X | A | X | B |
|---|---|---|---|
| 2 | b | 2 | x |
| . | . | 3 | y |
| . | . | 5 | v |

在输出的每一行中，前两列对应表 One（左表），最后两列对应表 Two（右表）。

因为这是右连接，所以表 Two（右表）中的所有行（无论是否匹配）都包含在输出中（最后两列）。只有当表 One（左表）中的行与表 Two 中的某行匹配时，才会在输出中显示（前两列）。

在此示例中，表 One 中只有一行与表 Two 中的 X 值匹配，这两个匹配行合并形成输出的第一行。在输出的其余行中，没有匹配，对应表 One 的列将设置为缺失值。

### 使用全外部连接

全外部连接检索两个表中的匹配行和不匹配行。

再次合并相同的两个表，这次使用全连接。PROC SQL 查询、表和输出如下所示：

```
proc sql;
select *
from one
full join
two
on one.x=two.x;
```

| X | A |
|---|---|
| 1 | a |
| 2 | b |
| 4 | d |

| X | B |
|---|---|
| 2 | x |
| 3 | y |
| 5 | v |

| X | A | X | B |
|---|---|---|---|
| 1 | a | . | . |
| 2 | b | 2 | x |
| . | . | 3 | y |
| 4 | d | . | . |
| . | . | 5 | v |

因为这是全连接，所以两个表中的所有行（无论是否匹配）都包含在输出中。表 One 和表 Two 之间只有一个匹配，因此只有一行输出在所有列中显示值。输出的其余行仅包含来自表 One 或表 Two 的值，其余列设置为缺失值。

### 示例：外部连接

现在你已经了解了三种外部连接的工作原理，请考虑一个需要使用外部连接的实际情况。

假设你想列出航空公司在三月份计划的所有航班，以及相应的延误信息（如果存在）。每个航班由航班日期和航班号共同标识。你的输出应显示以下数据：航班日期、航班号、目的地和延误分钟数。

你需要的数据存储在下面显示的两个表中。已标识每个表中的适用列。

| 表 | 相关列 |
| :--- | :--- |
| Sasuser.Marchflights | Date, FlightNumber, Destination |
| Sasuser.Flightdelays | Date, FlightNumber, Destination, Delay |

你的输出应包含上面列出的列以及以下所有行：

- 两个表中 Date 和 FlightNumber 值匹配的行
- Sasuser.Marchflights 中在 Sasuser.Flightdelays 中没有匹配行的行

要生成所需的输出，以下 PROC SQL 查询使用左外部连接，并将 Sasuser.Marchflights 指定为左（第一个）表。

```
proc sql outobs=20;
title 'All March Flights';
select m.date,
       m.flightnumber
           label='Flight Number',
       m.destination
           label='Left',
       f.destination
           label='Right',
       delay
           label='Delay in Minutes'
from sasuser.marchflights as m
       left join
       sasuser.flightdelays as f
       on m.date=f.date
          and m.flightnumber=
             f.flightnumber
order by delay;
```

请注意以下几点：

- SELECT 子句通过指定其源为 Sasuser.Marchflights 来消除重复的 Date 和 FlightNumber 列。但是，SELECT 子句列表指定两个表中的 Destination 列，并为每个列分配表别名以区分它们。
- ON 子句包含两个连接条件，用于在 Date 和 FlightNumber 两列上匹配表。

查询输出如下所示。

