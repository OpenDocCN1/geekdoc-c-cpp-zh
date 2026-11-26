

## 将关键字 ALL 和 CORR 与 EXCEPT 运算符一起使用

```sql
proc sql;
select *
from one
except corr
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
| 4 |
| 6 |

x 是两个表中唯一同名的列，因此 x 是 PROC SQL 检查并在输出中显示的唯一列。

在第一遍中，PROC SQL 从输出中消除了表 One 的第二行和第三行，因为它们在表内不唯一；它们包含与表 One 第一行中 x 的值重复的 x 值。在第二遍中，PROC SQL 消除了表 One 的第一行、第四行和第五行，因为每一行都包含与表 Two 某一行中的 x 值匹配的 x 值。输出显示表 One 中剩下的两行，即表 One 中唯一且表 Two 中没有匹配 x 值的行的行。

如果同时使用关键字 ALL 和 CORR，EXCEPT 运算符将显示第一个表中未出现在第二个表中的所有唯一行和重复行，并且只重叠并显示同名列。修改后的 PROC SQL 集运算、表 One 和 Two 以及输出如下所示：

```sql
proc sql;
   select *
   from one
   except all corr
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
| 4 |
| 6 |

再次，PROC SQL 只查看并显示两个表中同名的列：X。因为使用了 ALL 关键字，PROC SQL 不会消除表 One 中的任何重复行。因此，表 One 中与第一行重复的第二行和第三行会出现在输出中。PROC SQL 会从输出中消除表 One 的第一行、第四行和第五行，因为这三行中的每一行在表 Two 中都有对应的具有匹配 X 值的行。

正如本示例所示，当将 ALL 关键字与 EXCEPT 运算符一起使用时，除非表 One 中的行在表 Two 中有单独的匹配行，否则它不能从输出中消除。表 One 包含三行 X 值为 1 的行，但表 Two 只包含一行 X 值为 1 的行。表 Two 中的这一行导致表 One 中三个具有匹配 X 值的行中的第一行从输出中被消除。但是，表 Two 没有两个额外的 X 值为 1 的行，因此表 One 中的其他两行不会被消除，并且会出现在输出中。

## 示例：EXCEPT 运算符

EXCEPT 运算符可用于解决实际业务问题。假设您想显示公司所有新员工的姓名。没有表仅包含新员工的信息，因此您必须使用以下两个表中的数据。

| 表 | 相关列 |
|---|---|
| Sasuser.Staffchanges 列出所有新员工以及薪资或职位代码有变更的现有员工的信息 | FirstName, LastName |
| Sasuser.Staffmaster 列出所有现有员工的信息 | FirstName, LastName |

这两个表之间的关系如下图所示：

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_160_0.png)

这两个表的交集包括所有职位代码或薪资有变更的现有员工的信息。阴影部分，即 Sasuser.Staffchanges 中与 Sasuser.Staffmaster 不重叠的部分，包含您想要的人员的信息：新员工。

要将 Sasuser.Staffchanges 中的新员工与现有员工分开，您可以创建一个集运算，该运算显示第一个表（Sasuser.Staffchanges）中不存在于第二个表（Sasuser.Staffmaster）中的所有行。以下 PROC SQL 步骤解决了该问题：

```sql
proc sql;
   select firstname, lastname
   from sasuser.staffchanges
   except all
   select firstname, lastname
   from sasuser.staffmaster;
```

此 PROC SQL 集运算包括运算符 EXCEPT 和关键字 ALL。虽然您不希望输出包含重复行，但您已经知道这两个表中没有重复项。因此，指定 ALL 以防止 PROC SQL 对数据进行额外遍历，从而加快此查询的处理速度。

PROC SQL 仅比较 SELECT 子句中指定的列，并且这些列按指定的顺序进行比较。输出显示两名新员工的名和姓。

| FirstName | LastName |
|---|---|
| AMY | BRIDESTON |
| JIM | POWELL |

注意：在使用 EXCEPT 运算符的集运算中，SELECT 语句中列出表的顺序会产生影响。如果本示例中的表按相反顺序列出，输出将显示所有薪资或职位代码未发生变更的现有员工。

## 示例：内联视图中的 EXCEPT 运算符

此示例是前面集运算的变体。假设您想显示薪资或职位代码未发生变更的现有员工人数。再次，查询使用以下表和列。

| 表 | 相关列 |
|---|---|
| Sasuser.Staffchanges 列出所有新员工以及薪资或职位代码有变更的现有员工的信息 | FirstName, LastName |
| Sasuser.Staffmaster 列出所有现有员工的信息 | FirstName, LastName |

以下 PROC SQL 查询解决了此问题：

```sql
proc sql;
   select count(*) label='No. of Persons'
   from (select Empid
         from sasuser.staffmaster
         except all
         select Empid
         from sasuser.staffchanges);
```

此 PROC SQL 查询使用

- 带有星号 (*) 作为参数的 COUNT 函数，用于计算集运算返回的员工 ID 数量
- 内联视图中的集运算符 EXCEPT。

内联视图返回一个虚拟表，其中包含薪资或职位代码未发生变更的员工。然后将此虚拟表传递给 COUNT(*) 汇总函数，该函数计算虚拟表中的行数。输出显示有 144 名薪资或职位代码未发生变更的现有员工。

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_161_0.png)

## 使用 INTERSECT 集运算符

### 概述

集运算符 INTERSECT 执行以下两项操作：

- 选择两个表共有的唯一行
- 覆盖列。

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_162_0.png)

以下示例演示了 INTERSECT 单独使用以及与关键字 ALL 和 CORR 一起使用时的工作原理。

### 单独使用 INTERSECT 运算符

INTERSECT 运算符以与 EXCEPT 运算符相同的方式比较和覆盖列，即按列位置而不是列名进行比较。但是，INTERSECT 选择行的方式不同，并在输出中显示两个表共有的唯一行。以下 PROC SQL 集运算使用 INTERSECT 运算符组合先前介绍的表 One 和 Two：

```sql
proc sql;
select *
from one
intersect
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
| 3 | v |

表 One 和 Two 只有一个共同的唯一行，该行显示在输出中。（这是之前包含 EXCEPT 运算符的示例中被消除的同一行。）

### 将关键字 ALL 与 INTERSECT 运算符一起使用

向前面的 PROC SQL 查询添加关键字 ALL 可防止 PROC SQL 对数据进行额外遍历。如果表 One 和 Two 中有任何与其他共同行重复的共同行，它们也将包含在输出中。但是，如您所见，这些表中只有一个共同行。修改后的 PROC SQL 查询、表 One 和 Two 以及输出如下所示：

