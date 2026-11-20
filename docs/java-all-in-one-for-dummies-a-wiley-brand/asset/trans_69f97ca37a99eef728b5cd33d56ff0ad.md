

如果 select 语句包含 where 子句，则仅将符合条件的行包含在计算中。该语句用于查找表中 1970 年之前制作的电影数量：

```
mysql> select count(*) from movie where year < 1970;
+----------+
| count(*) |
+----------+
|        1 |
+----------+
1 row in set (0.00 sec)
```

结果是 2。

## 从多个表中选择数据

在现实世界中，大多数 select 语句从两个或多个表中检索数据。假设你想要一份当前借给朋友的所有电影列表。为此，你需要在数据库中创建另一个表，列出朋友的姓名以及他们借用的电影 ID。下面是一个创建此类表的 create table 语句：

```
create table friend (
  lastname varchar(50),
  firstname varchar(50),
  movieid int
);
```

现在用一些数据填充它，如下所示：

```
insert into friend (lastname, firstname, movieid)
  values ("Haskell", "Eddie", 3);
insert into friend (lastname, firstname, movieid)
  values ("Haskell", "Eddie", 5);
insert into friend (lastname, firstname, movieid)
  values ("Cleaver", "Wally", 9);
insert into friend (lastname, firstname, movieid)
  values ("Cleaver", "Wally", 2);
insert into friend (lastname, firstname, movieid)
  values ("Cleaver", "Wally", 3);
```

准备工作就绪后，你可以开始在单个 select 语句中同时使用 friend 和 movie 表。你只需要在 from 子句中列出这两个表，然后在 where 子句中提供一个关联表的条件，如下所示：

```
mysql> select lastname, firstname, title
    ->   from movie, friend
    ->   where movie.id = friend.movieid;
```

| lastname | firstname | title |
| --- | --- | --- |
| Haskell | Eddie | 星球大战 |
| Haskell | Eddie | 荣耀 |
| Cleaver | Wally | 国王的演讲 |
| Mondello | Lumpy | 年轻的弗兰肯斯坦 |
| Cleaver | Wally | 星球大战 |

5 行，耗时 0.00 秒

在这里，你可以看到哪些电影已被借出以及由谁持有。请注意，where 子句中的 id 和 movieid 列都限定了列所属表的名称。

下面是一个列出 Eddie Haskell 借用的所有电影的 select 语句：

```
mysql> select title from movie, friend
-> where movie.id = friend.movieid
-> and lastname = "Haskell";
```

| title |
| --- |
| 星球大战 |
| 荣耀 |

2 行，耗时 0.00 秒

那个家伙借走了你两部最好的电影！

请注意，在此示例中，你可以在 where 子句中引用 friend 表，即使你并未实际检索其任何列。不过，你仍必须在 from 子句中提及这两个表。

## 消除重复项

如果你只想知道所有借出电影的朋友的姓名，可以对 friend 表执行简单的 select，如下所示：

```
mysql> select lastname, firstname from friend;
```

| lastname | firstname |
| --- | --- |
| Haskell | Eddie |
| Haskell | Eddie |
| Cleaver | Wally |
| Mondello | Lumpy |
| Cleaver | Wally |

5 行，耗时 0.00 秒

不过，此结果集存在一个问题：Eddie Haskell 和 Wally Cleaver 各出现了两次。要是能消除重复行就好了，对吧？你的愿望在下一段中即可实现。

![](img/a7a3ea72276c112c1453bb006c12f3e8_801_0.png)

你可以通过在 select 语句中添加 distinct 关键字来消除重复行，如下所示：

```
mysql> select distinct lastname, firstname from friend;
+-----------+-----------+
| lastname  | firstname |
+-----------+-----------+
| Haskell   | Eddie     |
| Cleaver   | Wally     |
| Mondello  | Lumpy     |
+-----------+-----------+
3 rows in set (0.07 sec)
```

请注意，没有重复项出现；每个不同的姓名在结果集中只出现一次。

## 更新和删除行

你已经了解了如何创建数据库、插入行和检索结果集。现在剩下的就是更新和删除表中的数据。为此，你使用 update 和 delete 语句，如下文各节所述。我先讲解 delete 语句，因为其语法更简单。

### 使用 delete 语句

delete 语句的基本语法是

```
delete from table_name where condition;
```

下面是一条删除 ID 为 10 的电影的语句：

```
mysql> delete from movie where id = 10;
Query OK, 1 row affected (0.44 sec)
```

请注意，命令行客户端显示该语句影响了一行。你可以通过随后执行 select 语句来确认电影已被删除，如下所示：

```
mysql> select * from movie;
+----+----------------------+------+-------+
| id | title                | year | price |
+----+----------------------+------+-------+
|  1 | 美好人生             | 1946 | 14.95 |
|  2 | 年轻的弗兰肯斯坦     | 1974 | 16.95 |
|  3 | 星球大战             | 1977 | 17.95 |
|  4 | 公主新娘             | 1987 | 16.95 |
|  5 | 荣耀                 | 1989 | 14.95 |
|  6 | 游戏                 | 1997 | 14.95 |
|  7 | 恋恋情深             | 1998 | 19.95 |
|  8 | 丧尸乐园             | 2009 | 18.95 |
|  9 | 国王的演讲           | 2010 | 17.85 |
+----+----------------------+------+-------+
```

如你所见，ID 为 10 的电影已不见了。

如果 where 子句选中多行，则会删除所有选中的行，如本示例所示：

```
mysql> delete from friend where lastname = "Haskell";
Query OK, 2 rows affected (0.45 sec)
```

对 friend 表进行快速查询显示，Eddie Haskell 的两条记录均已删除，如下所示：

| lastname | firstname | movieid |
| --- | --- | --- |
| Cleaver | Wally | 9 |
| Mondello | Lumpy | 2 |
| Cleaver | Wally | 3 |

![](img/a7a3ea72276c112c1453bb006c12f3e8_802_0.png)

如果不包含 where 子句，则会删除整个表。该语句删除 movie 表中的所有行：

```
mysql> delete from movie;
Query OK, 9 rows affected (0.44 sec)
```

对 movie 表进行快速查询可确认其现在为空，如下所示：

```
mysql> select * from movie;
Empty set (0.00 sec)
```

幸运的是，你可以再次运行 create.sql 脚本来创建表。

### 使用 update 语句

update 语句会选中表中的一行或多行，然后修改选中行中一列或多列的值。其语法如下：

```
update table_name
set expressions...
where condition;
```

set 表达式类似于 Java 赋值语句。下面是一条将电影 8 的价格改为 18.95 的语句：

```
mysql> update movie set price = 18.95 where id = 8;
Query OK, 1 row affected (0.44 sec)
Rows matched: 1 Changed: 1 Warnings: 0
```

你可以使用快速 select 语句来验证价格是否已更改，如下所示：

```
mysql> select id, price from movie;
```

| id | price |
| --- | --- |
| 1 | 14.95 |
| 2 | 16.95 |
| 3 | 17.95 |
| 4 | 16.95 |
| 5 | 14.95 |
| 6 | 14.95 |
| 7 | 19.95 |
| 8 | 18.95 |
| 9 | 17.85 |

9 行，耗时 0.00 秒

要更新多列，请使用逗号分隔表达式。下面是一条更改 friend 表中 Eddie Haskell 姓名的语句：

```
mysql> update friend set lastname = "Bully",
-> firstname = "Big",
-> where lastname = "Haskell";
Query OK, 2 rows affected (0.46 sec)
Rows matched: 2 Changed: 2 Warnings: 0
```

同样，快速查询显示行已正确更新，如下所示：

```
mysql> select firstname, lastname from friend;
```

| firstname | lastname |
| --- | --- |
| Big | Bully |
| Big | Bully |
| Wally | Cleaver |
| Lumpy | Mondello |
| Wally | Cleaver |

5 行，耗时 0.00 秒

关于 update 语句，你还应该知道的最后一个技巧是，set 表达式可以包含计算。下面的语句将所有电影的价格提高 10%：

```
mysql> update movie set price = price * 1.1;
Query OK, 10 rows affected (0.46 sec)
Rows matched: 10 Changes: 10 Warnings: 0
```

下面是一个用于验证此更新是否成功的 select 语句：

```
mysql> select id, price from movie;
```

| id | price |
| --- | --- |
| 1 | 16.45 |
| 2 | 18.65 |
| 3 | 19.75 |
| 4 | 18.65 |
| 5 | 16.45 |
| 6 | 19.95 |
| 7 | 21.95 |
| 8 | 20.85 |
| 9 | 19.64 |
| 10 | 21.95 |

10 行，耗时 0.01 秒

