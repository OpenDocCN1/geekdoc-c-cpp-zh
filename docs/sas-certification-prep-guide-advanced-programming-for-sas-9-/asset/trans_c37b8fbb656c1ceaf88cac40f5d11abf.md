

```
full join
table2 as b
on a.g3 = b.g3
order by 1;
```

```
d. proc sql;
title 'Merged';
select z3, z, r
from table1 as a
full join
table2 as b
on a.g3 = b.g3
order by 1;
```

正确答案：c

要生成与 DATA 步骤和 PRINT 步骤相同的输出，PROC SQL 全外连接必须对重复列使用 COALESCE 函数，并将这些列指定为参数。

9. PROC SQL 内连接可以合并
- a. 最多 2 个表或内联视图，但多个连接可以链接在一起。
- b. 最多 32 个表或 2 个内联视图。
- c. 最多 32 个表，其中包括内联视图引用的任何表。
- d. 最多 2 个表和 32 个列。

正确答案：c

单个内连接中最多可以合并 32 个表。如果连接涉及视图（无论是内联视图还是 PROC SQL 视图），则计入 32 的限制的是视图底层的表的数量，而不是视图的数量。

10. 关于表别名使用的以下哪项陈述是错误的？
- a. 当引用不同库中相同的表名时，必须使用表别名。
- b. 可以使用关键字 AS 引用表别名。
- c. 当引用两个或多个表中相同的列名时，必须使用表别名（或完整表名）。
- d. 使用汇总函数时必须使用表别名。

正确答案：d

使用汇总函数不需要使用表别名。此处显示的其他关于表别名的所有陈述均为正确。

1. 关于不使用关键字的 EXCEPT、UNION 或 INTERSECT 集合运算符的集合操作，以下哪项陈述是错误的？
- a. 结果集中的列名由第一个表确定。
- b. 要进行叠加，列必须具有相同的数据类型。
- c. 要进行叠加，列必须具有相同的名称。
- d. 默认情况下，结果集中仅显示唯一行。

正确答案：c

在使用 EXCEPT、INTERSECT 或 UNION 运算符且不带关键字的集合操作中，列基于其在 SELECT 子句中的位置进行叠加。叠加列是否具有相同的名称无关紧要。当列被叠加时，列名取自 SELECT 子句中指定的第一个表。

2. 关键字 ALL 不能与以下哪个集合运算符一起使用？
- a. EXCEPT
- b. INTERSECT
- c. UNION
- d. OUTER UNION

正确答案：d

默认情况下，在处理包含 EXCEPT、INTERSECT 和 UNION 集合运算符的集合操作时，PROC SQL 会对数据进行额外遍历以消除重复行。关键字 ALL 用于抑制对表的额外遍历，允许重复行出现在结果集中。因为 OUTER UNION 集合运算符显示所有行，所以关键字 ALL 无效，不能与 OUTER UNION 一起使用。

3. 哪个 PROC SQL 步骤将 Summer 和 Winter 表合并以生成下面显示的输出？

| 月份 | 温度 | 降水量 |
|-------|------|--------|
| 7 | 78 | .05 |
| 8 | 85 | .04 |
| 9 | 83 | .15 |

| 月份 | 温度 | 降水量 |
|----|------|--------|
| 1 | 29 | .15 |
| 2 | 32 | .17 |
| 3 | 38 | .20 |
| 2 | 32 | .17 |

| 月份 | 温度 | 降水量 |
|-------|------|--------|
| 1 | 29 | .15 |
| 2 | 32 | .17 |
| 3 | 38 | .20 |
| 7 | 78 | .05 |
| 8 | 85 | .04 |
| 9 | 83 | .15 |

```
proc sql;
   select *
   from summer
   intersect all
   select *
   from winter;
```

```
proc sql;
   select *
   from summer
   outer union
   select *
   from winter;
```

```
proc sql;
   select *
   from summer
   union corr
   select *
   from winter;
```

```
proc sql;
   select *
   from summer
   union
   select *
   from winter;
```

正确答案：d

上面显示的输出包含两个表合并行集中所有唯一的行，并且列已按位置叠加。此输出由使用不带关键字的 UNION 集合运算符的集合操作生成。

4. 哪个 PROC SQL 步骤合并表但不叠加任何列？

```
proc sql;
   select *
   from groupa
   outer union
   select *
   from groupb;
```

```
proc sql;
   select *
   from groupa as a
   outer union corr
   select *
   from groupb as b;
```

```
proc sql;
   select coalesce(a.obs, b.obs)
      label='Obs', med, duration
   from groupa as a
   full join
   groupb as b
   on a.obs=b.obs;
```

```
proc sql;
   select *
   from groupa as a
   intersect
   select *
   from groupb as b;
```

正确答案：a

使用不带关键字的 OUTER UNION 集合运算符的 PROC SQL 集合操作是所示代码中唯一不在输出中叠加任何列的代码。

5. 关于关键字 CORRESPONDING，以下哪项陈述是错误的？
- a. 它不能与关键字 ALL 一起使用。
- b. 它按名称而不是按位置叠加列。
- c. 当用于 EXCEPT、INTERSECT 和 UNION 集合操作时，它会删除不在两个表中都存在的任何列。
- d. 当用于 OUTER UNION 集合操作时，它会导致同名列被叠加。

正确答案：a

关键字 CORRESPONDING (CORR) 可以单独使用，也可以与关键字 ALL 一起使用。

6. 哪个 PROC SQL 步骤从 Dogs 和 Pets 表生成以下输出？

| 姓名 | 价格 |
|------|-------|
| FIFI | $101 |
| GEORGE | $75 |
| SPARKY | $136 |
| TRUFFLE | $250 |

| 姓名 | 价格 | 到达日期 |
|------|-------|-----|
| ANA | $25 | 08JAN2002 |
| FIFI | $101 | 14MAR2002 |
| GAO | $57 | 08DEC2001 |
| GAO | $57 | 08DEC2001 |
| SPARKY | $136 | 16SEP2002 |
| TRUFFLE | $250 | 20DEC2002 |
| ZEUS | $500 | 08JUN2002 |

| 姓名 | 价格 |
|------|-------|
| ANA | $25 |
| GAO | $57 |
| ZEUS | $500 |

```
proc sql;
   select name, price
   from pets
   except all
   select *
   from dogs;
```

```
proc sql;
   select name, price
   from pets
   except
   select *
   from dogs;
```

```
proc sql;
   select name, price
   from pets
   except corr all
   select *
   from dogs;
```

```
proc sql;
   select *
   from dogs
   except corr
   select name, price
   from pets;
```

正确答案：b

此 PROC SQL 输出包括 Pets 表中未出现在 Dogs 表中的所有行。不显示重复项。包含不带关键字的 EXCEPT 集合运算符的 PROC SQL 集合操作会产生这些结果。

PROG1 和 PROG2 表分别列出了修读 PROG1 和 PROG2 课程的学生。哪个 PROC SQL 步骤会给出只修读 PROG1 课程的学生姓名？

### PROG1

| 名 | 姓 |
|-------|-------|
| Pete | Henry |
| Mary | Johnson |
| Alex | Kinsley |
| Dori | O'Neill |

### PROG2

| 名 | 姓 |
|-------|-------|
| Clara | Addams |
| Pete | Henry |
| Dori | O'Neil |
| Cindy | Phillips |
| Mandi | Young |

### 仅 PROG1

| 名 | 姓 |
|-------|-------|
| Alex | Kinsley |
| Mary | Johnson |

```
proc sql;
   select fname, lname
   from prog1
   intersect
   select fname, lname
   from prog2;
```

```
proc sql;
   select fname, lname
   from prog1
   except all
   select fname, lname
   from prog2;
```

```
proc sql;
   select *
   from prog2
   intersect corr
   select *
   from prog1;
```

```
proc sql;
   select *
   from prog2
   union
   select *
   from prog1;
```

正确答案：b

集合运算符 EXCEPT 返回第一个表中*不*出现在第二个表中的所有行。关键字 ALL 抑制 PROC SQL 为消除重复行而对数据进行的额外遍历。单独使用 EXCEPT 运算符也会产生问题中指定的输出。

8. 哪个 PROC SQL 步骤将返回修读 PROG1、PROG2 或两个班级的所有学生姓名？

| 名 | 姓 |
|-------|-------|
| Pete | Henry |
| Mary | Johnson |
| Alex | Kinsley |
| Dori | O'Neil |

| 名 | 姓 |
|-------|-------|
| Clara | Addams |
| Pete | Henry |
| Dori | O'Neil |
| Cindy | Phillips |
| Mandi | Young |

| 名 | 姓 |
|-------|-------|
| Alex | Kinsley |
| Cindy | Phillips |
| Clara | Addams |
| Dori | O'Neil |
| Mandi | Young |
| Mary | Johnson |
| Pete | Henry |

- a. proc sql;
   select fname, lname
   from prog1
   intersect
   select fname, lname
   from prog2;

- b. proc sql;
   select fname, lname
   from prog1
   outer union corr
   select fname, lname
   from prog2;

- c. proc sql;
   select fname, lname
   from prog1
   union
   select fname, lname
   from prog2;

- d. proc sql;
   select fname, lname
   from prog1
   except corr
   select fname, lname
   from prog2;

正确答案：c

