

mysql> SELECT *
-> FROM movies
-> WHERE year IN (1995, 1999);

6 行，用时 0.00 秒

### 示例 13.15 IN 运算符

LIKE 运算符用于过滤字符串。LIKE 可与 % 通配符占位符一起使用，后者表示任何字符或字符序列。% 可按三种不同方式在字符串中指定模式，如表 13.3 所示。

| 用法 | 描述 |
|---|---|
| LIKE 'text%' | 以给定前缀开头的文本 |
| LIKE '%text' | 以给定后缀结尾的文本 |
| LIKE '%text%' | 包含给定子字符串的文本 |

### 表 13.3 带 % 通配符的 LIKE 运算符

示例 13.16 查找所有名字以 'cla' 开头的演员。LIKE 模式不区分大小写；尽管模式 'cla%' 是小写，但结果包含名字以大写 C 开头的行。

```
mysql> SELECT *
-> FROM actors
-> WHERE first_name LIKE 'cla%';

4 rows in set (0.00 sec)
```

### 示例 13.16 LIKE 运算符

% 匹配零个或多个字符，但 _ 占位符恰好匹配一个字符。示例 13.17 查找所有名字恰好包含两个字母的演员。

```
mysql> SELECT *
-> FROM actors
-> WHERE first_name LIKE '_';
```

| ID | 名 | 姓 | 性别 |
|---|---|---|---|
| 163893 | Ed | Gale | M |
| ... | ... | ... | ... |
| 275761 | Al | Lettieri | M |
| ... | ... | ... | ... |
| 434562 | Sy | Sher | M |
| 445292 | Ed | Snodderly | M |
| 461413 | Bo | Svenson | M |
| 477860 | Cy | Town | M |
| ... | ... | ... | ... |

13 行，用时 0.02 秒

### 示例 13.17 带 _ 通配符的 LIKE 运算符

## 将 AND 与 OR 与多个谓词结合

到目前为止，我们一直使用单个谓词来过滤查询。很多时候，您希望根据多个不同的条件获取一组结果。您可以通过使用 AND 和 OR 运算符将多个不同的谓词连在一起来实现这一点。例如，示例 13.18 中的查询检索所有制作于 1990 年至 2000 年之间且排名高于 8.5 的电影。

```
mysql> SELECT *
-> FROM movies
-> WHERE year BETWEEN 1990 AND 2000
-> AND rank > 8.5;
```

| ID | 名称 | 年份 | 排名 |
|---|---|---|---|
| 210511 | Memento | 2000 | 8.7 |
| 267038 | Pulp Fiction | 1994 | 8.7 |
| 297838 | Shawshank Redemption, The | 1994 | 9 |

3 行，用时 0.00 秒

### 示例 13.18 带有多个条件的 WHERE 子句

AND 的优先级高于 OR，但可以使用括号来强制指定优先级。MySQL 参考手册提供了运算符优先级的完整列表。

## 13.2.5 对结果排序：ORDER BY, LIMIT

如果您希望查询结果按特定顺序返回，可以使用 ORDER BY 子句请求此顺序。其语法如示例 13.19 所示。

```
SELECT column(s)
FROM table
WHERE predicate(s)
ORDER BY column(s) [ASC | DESC]
```

### 示例 13.19 ORDER BY 子句的语法模板

您列出希望按其对结果进行排序的列，结果将按这些列的顺序排序。如果列出多个列，数据将首先按第一个列排序，并使用后续列来打破平局。默认情况下，结果按升序（递增）顺序显示，但您可以通过在 ORDER BY 子句中的每个列后指定 ASC（升序）或 DESC（降序）来更改此设置。示例 13.20 按字母顺序列出所有导演的姓氏。

```
mysql> SELECT last_name
-> FROM directors
-> ORDER BY last_name;
```

| 姓氏 |
|-----------|
| Adamson |
| Aronofsky |
| Braff |
| ... |
| Verhoeven |
| Wachowski |

33 行，用时 0.00 秒

### 示例 13.20 ORDER BY 子句

示例 13.21 演示了按多个列排序：检索所有导演的名和姓，首先按姓氏升序（A-Z）排序，然后按名字降序（Z-A）排序。

```
mysql> SELECT *
-> FROM directors
-> ORDER BY last_name, first_name DESC;
```

| ID | 名 | 姓 |
|----|------------|-----------|
| 429 | Andrew | Adamson |
| 2931 | Darren | Aronofsky |
| 9247 | Zach | Braff |
| 11652 | James (I) | Cameron |
| 14927 | Ron | Clements |
| 15093 | Joel | Coen |
| 15092 | Ethan | Coen |
| 15906 | Sofia | Coppola |
| 15981 | Francis Ford | Coppola |
| ... | ... | ... |
| 83617 | Larry | Wachowski |
| 83616 | Andy | Wachowski |

33 行，用时 0.05 秒

### 示例 13.21 对多个列进行排序的 ORDER BY 子句

与 ORDER BY 有些类似的子句称为 LIMIT。LIMIT 子句接受一个整数参数 N，并将查询结果限制为仅返回查询的前 N 个结果。

```
mysql> SELECT *
    -> FROM directors
    -> ORDER BY last_name, first_name DESC
    -> LIMIT 3;
```

| ID | 名 | 姓 |
|---|---|---|
| 429 | Andrew | Adamson |
| 2931 | Darren | Aronofsky |
| 9247 | Zach | Braff |

3 行，用时 0.01 秒

### 示例 13.22 LIMIT 子句

## 13.2.6 聚合数据：GROUP BY, HAVING

有时您希望对一组结果收集聚合数据。例如，假设您想知道每年发行的所有电影的平均评分，以帮助找出哪一年的整体电影制作“最好”。您可以在服务器上的代码中手动自行计算，但 SQL 有命令可以为您完成此操作。SQL 中有特殊的聚合函数，可对结果集中的所有行执行汇总计算。表 13.4 汇总了这些特殊函数。

| AVG | COUNT | GROUP_CONCAT | MAX |
|---|---|---|---|
| MIN | STD (or STDDEV) | SUM | VARIANCE |

### 表 13.4 SQL 聚合函数

这些聚合函数被插入到查询中，就好像它们是列名一样。对它们执行 SELECT 会导致查询将它们作为列包含在内。示例 13.23 演示了使用 AVG 函数来了解自 2000 年以来发行的所有电影的平均评分。示例 13.24 显示排名至少为 8.8 的电影数量。（在小型 IMDB 数据集中有三部：教父、肖申克的救赎和星球大战。）

```
mysql> SELECT AVG(rank) FROM movies WHERE year >= 2000;
+-------------+
| AVG(rank)   |
+-------------+
| 7.76666673024495 |
+-------------+
1 row in set (0.00 sec)
```

### 示例 13.23 使用 SQL 聚合函数

```
mysql> SELECT COUNT(*) FROM movies WHERE rank >= 8.8;
+----------+
| COUNT(*) |
+----------+
|        3 |
+----------+
1 row in set (0.00 sec)
```

### 示例 13.24 使用 COUNT 聚合函数

## GROUP BY 子句

假设我们想找出每年发行的电影的平均排名。要实现此目标，我们需要另一段语法。SQL GROUP BY 子句修改聚合函数的行为，使其不再将每行的值聚合为一个结果，而是查找给定列中具有相同值的所有行，并将这些行聚合为一个结果，从而使每个唯一列值都有一个聚合结果。示例 13.25 演示了其一般语法。

```
SELECT column1, column2, ..., columnN
FROM table
GROUP BY column;
```

### 示例 13.25 GROUP BY 子句的语法模板

例如，如果按 year 分组，则会合并同一年发行的所有电影；如果按 rank 分组，则会合并排名相同的所有电影；以此类推。示例 13.26 显示了满足我们原始意图的查询。请注意，我们同时选择 year 和 AVG 结果作为列，以便我们可以知道哪个聚合结果对应哪一年。

```
mysql> SELECT year, AVG(rank) FROM movies WHERE year >= 2000 GROUP BY year;
+------+----------------+
| year | AVG(rank)      |
+------+----------------+
| 2000 | 7.42500007152557 |
| 2001 | 7.50000015894572 |
| 2003 | 8.16666666666667 |
| 2004 | 8.25           |
| 2005 | 7.9            |
+------+----------------+
5 rows in set (0.00 sec)
```

### 示例 13.26 将 GROUP BY 与聚合结果一起使用

如果您想对聚合列进行排序，或在查询的其他地方使用它们的值，最好使用之前用于命名表和列的相同语法为它们命名。例如，要将 AVG 结果称为 average 并按该顺序排序，您可以编写：

```
SELECT year, AVG(rank) average FROM movies WHERE year >= 2000
GROUP BY year ORDER BY average;
```

