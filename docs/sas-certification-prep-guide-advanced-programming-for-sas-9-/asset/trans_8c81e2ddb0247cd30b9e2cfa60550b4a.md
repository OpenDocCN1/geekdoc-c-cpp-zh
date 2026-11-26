

```
proc sql;
select *
from one
union all corr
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

| X |
|---|
| 1 |
| 1 |
| 1 |
| 2 |
| 3 |
| 4 |
| 6 |
| 1 |
| 2 |
| 3 |
| 3 |
| 5 |

## 示例：UNION 操作符

UNION 操作符可用于解决实际业务问题。假设您正在根据健康诊所的数据生成报告。您希望显示 1998 年进行的个别患者压力测试结果，随后显示 1999 年进行的压力测试结果。为此，您将使用 UNION 操作符合并表 Sasuser.Stress98 和 Sasuser.Stress99。这两个表结构相似：

- 两个表都包含名称相同的九个列
- 每一行都包含单个患者的数据。

您不确定表中是否包含重复记录，但不希望输出中包含重复项。由于这两个表具有相同的列结构，您可以按位置覆盖列，因此不需要 CORR 关键字。下面显示了 PROC SQL 集合操作及其输出（行按 ID 排序。）：

```
proc sql;
select *
from sasuser.stress98
union
select *
from sasuser.stress99;
```

| ID | 姓名 | 性别 | 身高 | 体重 | 运行时间 | 脉搏 | 最大脉搏 | 氧气 | 年份 |
|---|---|---|---|---|---|---|---|---|---|
| 2455 | Bailey | M | 71 | 180 | 128 | 12 | 38 | 0 | 1990 |
| 2462 | Adams, C | F | 60 | 111 | 113 | 10 | 30 | . | 1998 |
| 2501 | Brinegar, T | F | 70 | 177 | 138 | 11 | 12 | 1 | 1993 |
| 2523 | Johnson, B | M | 68 | 162 | 114 | 9 | 42 | 8 | 1993 |
| 2530 | Lawton, K | F | 75 | 158 | 141 | 11 | 40 | 0 | 1990 |
| 2544 | Jones, M | M | 75 | 167 | 136 | 12 | 26 | 0 | 1999 |
| 2552 | Richardson, P | F | 60 | 132 | 139 | 15 | 41 | 0 | 1999 |
| 2553 | Kipp, E | M | 75 | 197 | 122 | 12 | 13 | . | 1993 |
| 2601 | Pitts, D | M | 71 | 192 | 116 | 10 | 22 | 9 | 1990 |
| 2607 | Martinez, O | M | 68 | 164 | 113 | 10 | 44 | 1 | 1990 |
| 2671 | Toner, A | M | 63 | 161 | 141 | 15 | 21 | . | 1990 |
| 2672 | Johnson, M | F | 74 | 177 | 138 | 12 | 11 | 0 | 1999 |
| 2674 | Peterson, V | M | 56 | 164 | 137 | 14 | 9 | 0 | 1990 |
| 2676 | Daggett, M | F | 74 | 132 | 113 | 11 | 26 | 1 | 1990 |
| 2678 | Carter, L | M | 75 | 158 | 106 | 14 | 27 | . | 1990 |
| 2579 | Underwood, K | F | 72 | 165 | 127 | 13 | 18 | 5 | 1990 |
| 2594 | Tateishi, Y | M | 76 | 162 | 135 | 10 | 7 | 0 | 1996 |
| 2636 | Smith, B | M | 67 | 153 | 119 | 12 | 22 | 1 | 1990 |
| 2688 | Vann, D | M | 70 | 182 | 138 | 15 | 41 | 0 | 1990 |
| 2958 | Vukich, K | M | 78 | 198 | 136 | 14 | 57 | 1 | 1999 |
| 2995 | Vivian, C | F | 77 | 172 | 106 | 12 | 12 | 5 | 1999 |

如果您确定这些表中没有重复记录，可以添加 ALL 关键字，通过避免对数据进行额外遍历来加快处理速度。

## 示例：UNION 操作符和汇总函数

我们可以演示另一个实际业务问题，以了解如何将汇总函数与集合操作符（在此示例中为 UNION）一起使用。假设您想显示常旅客计划成员的以下汇总数据：总获得点数、总使用点数和总行程里程。这三个值都可以通过对表 Sasuser.Frequentflyers 中的列使用汇总函数来计算。

您可能会问，当只涉及一个表时，为什么需要集合操作。如果您希望将三个汇总值水平显示在三个单独的列中，可以在不使用集合操作的情况下解决该问题，使用以下简单的 SELECT 语句：

```
proc sql;
select sum(pointsearned) format=comma12.
label='Total Points Earned',
sum(pointsused) format=comma12.
label='Total Points Used',
sum(milestraveled) format=comma12.
label='Total Miles Traveled'
from sasuser.frequentflyers;
```

| 总获得点数 | 总使用点数 | 总行程里程 |
|---|---|---|
| 10,583,463 | 4,429,670 | 10,477,963 |

但是，假设您希望将三个值垂直显示在单个列中。要生成此输出，您需要在同一表上创建三个不同的查询，然后使用两个 UNION 集合操作符来合并三个查询结果：

```
proc sql;
	title 'Points and Miles Traveled';
	title2 'By Frequent Flyers';
	select 'Total Points Traveled:',
		sum(MilesTraveled) format=comma12.
	from sasuser.frequentflyers
	union
	select 'Total Points Earned:',
		sum(PointsEarned) format=comma12.
	from sasuser.frequentflyers
	union
	select 'Total Points Used:',
		sum(PointsUsed) format=comma12.
	from sasuser.frequentflyers;
```

每个 SELECT 子句定义两个列：一个作为标签的字符常量和汇总值。输出如下所示。

| 常旅客的点数和行程里程 |
| :--- |
| 总获得点数: 10,583,463 |
| 总行程里程: 10,477,963 |
| 总使用点数: 4,429,670 |

注意：前面的程序读取了同一表三次，因此它*不是*解决此问题的最高效方法。

## 使用 OUTER UNION 集合操作符

### 概述

集合操作符 OUTER UNION 通过以下方式连接查询结果：

- 从两个表中选择所有行（包括唯一行和非唯一行）
- 不覆盖列。

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_174_0.png)

我们可以演示 OUTER UNION 单独使用以及与 CORR 关键字一起使用时的工作原理。ALL 关键字不用于 OUTER UNION，因为该操作符的默认操作是将所有行包含在输出中。

## 单独使用 OUTER UNION 操作符

假设您想显示表 One 和 Two 中的所有行，而不重叠列。包含 OUTER UNION 操作符、这两个表及其输出的 PROC SQL 集合操作如下所示：

```
proc sql;
select *
from one
outer union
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

| X | A | X | B |
|---|---|---|---|
| 1 | a | | |
| 1 | a | | |
| 1 | b | | |
| 2 | c | | |
| 3 | v | | |
| 4 | e | | |
| 6 | g | | |
| | | 1 | x |
| | | 2 | y |
| | | 3 | z |
| | | 3 | v |
| | | 5 | w |

在输出中，列_未_被覆盖。相反，会显示两个表中的所有四个列。输出的每一行在对应另一个表的两个列中都包含缺失值。

## 将 CORR 关键字与 OUTER UNION 操作符一起使用

前面的集合操作输出包含两个同名列。要覆盖具有共同名称的列，请向集合操作添加 CORR 关键字：

```
proc sql;
select *
from one
outer union corr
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

| X | A | B |
|---|---|---|
| 1 | a | |
| 1 | a | |
| 1 | b | |
| 2 | c | |
| 3 | v | |
| 4 | e | |
| 6 | g | |
| 1 | | x |
| 2 | | y |
| 3 | | z |
| 3 | | v |
| 5 | | w |

修改后的集合操作输出仅包含三个列，因为两个名为 x 的列已被覆盖。

## 示例：OUTER UNION 操作符

许多业务情况都需要连接两个或多个表。例如，假设您想显示为航空公司工作的所有机械师的员工编号、职位代码和薪水。机械师工作有三个级别，每个级别都有单独的表包含该级别机械师的数据：Sasuser.Mechanicslevel1、Sasuser.Mechanicslevel2 和 Sasuser.Mechanicslevel3。这些表都包含相同的三个列。

以下 PROC SQL 步骤使用两个 OUTER UNION 操作符来连接表，并使用 CORR 关键字来覆盖具有共同名称的列：

```
proc sql;
   select *
   from sasuser.mechanicslevel1
   outer union corr
   select *
   from sasuser.mechanicslevel2
   outer union corr
   select *
   from sasuser.mechanicslevel3;
```

| 员工 ID | 职位代码 | 薪水 |
|---|---|---|
| 1400 | ME1 | $41,677 |
| 1403 | ME1 | $39,301 |
| 1120 | ME1 | $40,067 |
| 1121 | ME1 | $40,757 |
| 1412 | ME1 | $38,919 |
| 1200 | ME1 | $38,942 |
| 1995 | ME1 | $40,334 |
| 1418 | ME1 | $39,207 |
| 1653 | ME2 | $49,151 |
| 1782 | ME2 | $49,483 |
| 1244 | ME2 | $51,695 |
| 1065 | ME2 | $49,126 |
| 1129 | ME2 | $48,901 |
| 1406 | ME2 | $49,259 |
| 1356 | ME2 | $51,617 |
| 1292 | ME2 | $51,367 |
| 1440 | ME2 | $50,060 |
| 1900 | ME2 | $49,147 |
| 1423 | ME2 | $50,082 |
| 1432 | ME2 | $49,458 |
| 1050 | ME2 | $49,234 |
| 1105 | ME2 | $48,727 |
| 1499 | ME3 | $60,235 |
| 1409 | ME3 | $58,171 |
| 1379 | ME3 | $59,170 |
| 1521 | ME3 | $58,136 |
| 1385 | ME3 | $61,460 |
| 1420 | ME3 | $60,299 |
| 1882 | ME3 | $58,153 |

