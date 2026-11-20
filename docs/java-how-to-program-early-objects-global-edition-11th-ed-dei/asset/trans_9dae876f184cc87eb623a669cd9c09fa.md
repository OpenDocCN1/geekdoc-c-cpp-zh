

例如，要从表 Titles 中选择 Copyright 日期大于 2013 的 Title、EditionNumber 和 Copyright 列，请使用查询

```
SELECT Title, EditionNumber, Copyright
FROM Titles
WHERE Copyright > '2013'
```

SQL 中的字符串由单引号 (') 而非双引号 (") 分隔。图 24.12 显示了前面查询的结果。

| 书名 | 版次 | 版权年份 |
| --- | --- | --- |
| Java How to Program | 10 | 2015 |
| Java How to Program, Late Objects Version | 10 | 2015 |
| Visual Basic 2012 How to Program | 6 | 2014 |
| Visual C# 2012 How to Program | 5 | 2014 |
| C++ How to Program | 9 | 2014 |
| Android How to Program | 2 | 2015 |
| Android for Programmers: An App-Driven Approach, Volume 1 | 2 | 2014 |

图 24.12 | 表 Titles 中版权年份在 2013 年之后的书名示例。

## 模式匹配：零个或多个字符

WHERE 子句条件可以包含运算符 <、>、<=、>=、=、<>（不等于）和 LIKE。运算符 LIKE 用于使用通配符百分号 (%) 和下划线 (_) 进行模式匹配。模式匹配允许 SQL 搜索与给定模式匹配的字符串。

包含百分字符 (%) 的模式将搜索在模式中百分字符位置处有零个或多个字符的字符串。例如，下一个查询定位所有姓氏以字母 D 开头的作者的行：

```
SELECT AuthorID, FirstName, LastName
FROM Authors
WHERE LastName LIKE 'D%'
```

此查询选择图 24.13 中显示的三行——五位作者中有三位的姓氏以字母 D 开头（后跟零个或多个字符）。WHERE 子句的 LIKE 模式中的 % 符号表示 LastName 中字母 D 后面可以出现任意数量的字符。模式字符串由单引号字符括起来。

| 作者 ID | 名 | 姓 |
| --- | --- | --- |
| 1 | Paul | Deitel |
| 2 | Harvey | Deitel |
| 3 | Abbey | Deitel |

图 24.13 | Authors 表中姓氏以 D 开头的作者。

**可移植性提示 24.1**
请参阅数据库系统的文档，以确定 SQL 在您的系统上是否区分大小写，并确定 SQL 关键字（例如 LIKE 运算符）的语法。

## 模式匹配：任意字符

模式字符串中的下划线 (_) 指示模式中该位置处的单个通配符字符。例如，以下查询定位所有姓氏以任意字符（由 _ 指定）开头，后跟字母 o，再后跟任意数量的其他字符（由 % 指定）的作者的行：

```
SELECT AuthorID, FirstName, LastName
FROM Authors
WHERE LastName LIKE '_o%'
```

前面的查询生成图 24.14 中显示的行，因为我们的数据库中只有一位作者的姓氏第二个字母是字母 o。

| 作者 ID | 名 | 姓 |
| --- | --- | --- |
| 5 | Michael | Morganno |

图 24.14 | Authors 表中姓氏第二个字母为 o 的唯一作者。

## 24.4.3 ORDER BY 子句

查询结果中的行可以使用可选的 ORDER BY 子句按升序或降序排序。带有 ORDER BY 子句的查询的基本形式是

```
SELECT columnName1, columnName2, ... FROM tableName ORDER BY columns ASC
SELECT columnName1, columnName2, ... FROM tableName ORDER BY column DESC
```

其中 ASC 指定升序（从低到高），DESC 指定降序（从高到低），column 指定排序所依据的列。例如，要按姓氏升序获取作者列表（图 24.15），请使用查询

```
SELECT AuthorID, FirstName, LastName
FROM Authors
ORDER BY LastName ASC
```

| 作者 ID | 名 | 姓 |
| --- | --- | --- |
| 1 | Paul | Deitel |
| 2 | Harvey | Deitel |
| 3 | Abbey | Deitel |
| 5 | Michael | Morganno |
| 4 | Dan | Quirk |

图 24.15 | 按 LastName 升序排列的 Authors 表示例数据。

### 降序排序

默认排序顺序为升序，因此 ASC 是可选的。要按姓氏降序获取相同的作者列表（图 24.16），请使用查询

```
SELECT AuthorID, FirstName, LastName
FROM Authors
ORDER BY LastName DESC
```

| 作者 ID | 名 | 姓 |
| --- | --- | --- |
| 4 | Dan | Quirk |
| 5 | Michael | Morganno |
| 1 | Paul | Deitel |
| 2 | Harvey | Deitel |
| 3 | Abbey | Deitel |

图 24.16 | 按 LastName 降序排列的 Authors 表示例数据。

### 按多列排序

可以使用多列进行排序，ORDER BY 子句的形式为

```
ORDER BY column1 sortingOrder, column2 sortingOrder, ...
```

其中 sortingOrder 可以是 ASC 或 DESC。各列的 sortingOrder 不必相同。查询

```
SELECT AuthorID, FirstName, LastName
FROM Authors
ORDER BY LastName, FirstName
```

按姓氏升序对所有行进行排序，然后按名升序排序。如果任何行具有相同的姓氏值，则按名排序后返回（图 24.17）。

| 作者 ID | 名 | 姓 |
| --- | --- | --- |
| 3 | Abbey | Deitel |
| 2 | Harvey | Deitel |
| 1 | Paul | Deitel |
| 5 | Michael | Morganno |
| 4 | Dan | Quirk |

图 24.17 | Authors 表按 LastName 和 FirstName 升序排列的示例数据。

### 组合 WHERE 和 ORDER BY 子句

WHERE 和 ORDER BY 子句可以组合在一个查询中，如

```
SELECT ISBN, Title, EditionNumber, Copyright
FROM Titles
WHERE Title LIKE '%How to Program'
ORDER BY Title ASC
```

该查询返回 Titles 表中标题以 “How to Program” 结尾的每本书的 ISBN、Title、EditionNumber 和 Copyright，并按 Title 升序排序。查询结果如图 24.18 所示。

| ISBN | 书名 | 版次 | 版权年份 |
| --- | --- | --- | --- |
| 027379339X | Android How to Program | 2 | 2015 |
| 027376843 | C How to Program | 7 | 2013 |
| 0273793292 | C++ How to Program | 9 | 2014 |
| 027364020 | Internet & World Wide Web How to Program | 5 | 2012 |
| 1292018194 | Java How to Program | 10 | 2015 |
| 0273793284 | Visual Basic 2012 How to Program | 6 | 2014 |
| 0273793306 | Visual C# 2012 How to Program | 5 | 2014 |
| 013208371X | Visual C++ 2008 How to Program | 2 | 2008 |

图 24.18 | 表 Titles 中标题以 How to Program 结尾的书籍示例，按 Title 升序排列。

## 24.4.4 合并多个表的数据：INNER JOIN

数据库设计师通常将相关数据拆分到单独的表中，以确保数据库不会冗余存储数据。例如，在图书数据库中，AuthorISBN 表存储作者及其对应书名之间的关系数据。如果不将此信息分离到单独的表中，我们需要在 Titles 表的每个条目中包含作者信息。这将导致数据库为编写多本书的作者存储重复的作者信息。通常，有必要将多个表的数据合并为单个结果。这称为连接表，由 INNER JOIN 运算符指定，该运算符通过匹配表共有列中的值来合并两个表的行。INNER JOIN 的基本形式是：

```
SELECT columnName1, columnName2, ...
FROM table1
INNER JOIN table2
ON table1.columnName = table2.columnName
```

INNER JOIN 的 ON 子句指定每个表中用于比较以确定合并哪些行的列——一个是主键，另一个是正在连接的表中的外键。例如，以下查询生成作者列表，并附带每位作者编写的书籍的 ISBN：

```
SELECT FirstName, LastName, ISBN
FROM Authors
INNER JOIN AuthorISBN
ON Authors.AuthorID = AuthorISBN.AuthorID
ORDER BY LastName, FirstName
```

该查询合并 Authors 表的 FirstName 和 LastName 列与 AuthorISBN 表的 ISBN 列，并按 LastName 升序对结果进行排序。

