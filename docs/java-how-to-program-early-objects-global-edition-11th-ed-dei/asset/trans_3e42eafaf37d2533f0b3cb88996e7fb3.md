

- 24.1 简介
- 24.2 关系数据库
- 24.3 图书数据库
- 24.4 SQL
  - 24.4.1 基本 SELECT 查询
  - 24.4.2 WHERE 子句
  - 24.4.3 ORDER BY 子句
  - 24.4.4 合并多个表的数据：INNER JOIN
  - 24.4.5 INSERT 语句
  - 24.4.6 UPDATE 语句
  - 24.4.7 DELETE 语句
- 24.5 设置 Java DB 数据库
  - 24.5.1 在 Windows 上创建本章数据库
  - 24.5.2 在 macOS 上创建本章数据库
  - 24.5.3 在 Linux 上创建本章数据库
- 24.6 连接到数据库并查询数据库
  - 24.6.1 自动驱动程序发现
  - 24.6.2 连接到数据库
  - 24.6.3 创建用于执行查询的语句
  - 24.6.4 执行查询
  - 24.6.5 处理查询的 ResultSet
- 24.7 查询图书数据库
  - 24.7.1 ResultSetTableModel 类
  - 24.7.2 DisplayQueryResults 应用程序的 GUI
  - 24.7.3 DisplayQueryResultsController
- 24.8 RowSet 接口
- 24.9 PreparedStatements
  - 24.9.1 使用 PreparedStatements 的 AddressBook 应用程序
  - 24.9.2 Person 类
  - 24.9.3 PersonQueries 类
  - 24.9.4 AddressBook GUI
  - 24.9.5 AddressBookController 类
- 24.10 存储过程
- 24.11 事务处理
- 24.12 总结

摘要 | 自测练习 | 自测练习答案 | 练习

## 24.1 简介

数据库是有组织的数据集合。有多种不同的策略用于组织数据，以便于轻松访问和操作。数据库管理系统（DBMS）为许多用户提供存储、组织、检索和修改数据的机制。数据库管理系统允许在不关心数据内部表示的情况下访问和存储数据。

### *结构化查询语言*

当今最流行的数据库系统是 _关系数据库_（第 24.2 节）。一种名为 SQL 的语言——发音为“sequel”或逐字母拼读——是国际标准语言，几乎 universally 与关系数据库一起用于执行查询（即，请求满足给定条件的信息）和操作数据。[注：在学习 SQL 时，你会看到一些作者写“a SQL 语句”（假设发音为“sequel”），另一些作者写“an SQL 语句”（假设逐字母发音）。在本书中，我们将 SQL 发音为“sequel”。]

### *流行的关系数据库管理系统*

一些流行的专有关系数据库管理系统（RDBMS）包括 Microsoft SQL Server、Oracle、Sybase 和 IBM DB2，PostgreSQL、MariaDB 和 MySQL 是流行的开源 DBMS，任何人都可以免费下载和使用。JDK 8 自带一个名为 Java DB 的纯 Java RDBMS——即 Oracle 品牌的 Apache Derby™。

## JDBC

Java 程序使用 Java 数据库连接（JDBC™）API 与数据库交互。JDBC 驱动程序使 Java 应用程序能够连接到特定 DBMS 中的数据库，并允许你使用 JDBC API 操作该数据库。

软件工程观察 24.1
JDBC API 是可移植的——相同的代码可以操作各种 RDBMS 中的数据库。

大多数流行的数据库管理系统都提供 JDBC 驱动程序。在本章中，我们介绍 JDBC 并使用它来操作 Java DB 数据库。我们在此演示的技术可用于操作具有 JDBC 驱动程序的其他数据库。如果没有，第三方供应商为许多 DBMS 提供 JDBC 驱动程序。

## Java Persistence API (JPA)

在第 29 章的在线内容中，我们介绍 Java Persistence API（JPA）。在该章中，你将学习如何自动生成表示数据库表及其之间关系的 Java 类——即对象关系映射——然后使用这些类的对象与数据库交互。如你所见，将数据存储到数据库中以及从数据库中检索数据将由系统为你处理——你在本章学到的许多 JDBC 技术通常由 JPA 隐藏。

## JDK 9 注意

从 JDK 9 开始，Oracle 不再将 Java DB 与 JDK 捆绑。如果你使用 JDK 9 配合本章，请在继续本章示例之前，按照 Apache Derby 的下载和安装说明进行操作：

http://db.apache.org/derby/papers/DerbyTut/install_software.html#ldb

## 24.2 关系数据库

关系数据库是数据的逻辑表示，允许在不考虑其物理结构的情况下访问数据。关系数据库以表格形式存储数据。图 24.1 展示了人事系统中可能使用的示例表。表名为 Employee，其主要目的是存储员工的属性。表由行组成，每行描述一个单一实体——在图 24.1 中，即一名员工。行由列组成，列中存储值。该表包含六行。每行的 Number 列是表的主键——一个（或一组）对每行都具有唯一值的列。这保证了每行都可以通过其主键进行标识。主键列的良好示例包括社会安全号码、员工 ID 号以及库存系统中的零件号，因为这些列中的值都保证是唯一的。图 24.1 中的行按主键顺序显示。在此情况下，行按主键升序排列，但也可以按降序排列，或者根本没有特定顺序。

每列代表一个不同的数据属性。行在表中是唯一的（按主键），但特定列值可能在行之间重复。例如，Employee 表的 Department 列中有三个不同的行包含数字 413。

| 编号 | 姓名 | 部门 | 薪水 | 地点 |
| :--- | :--- | :--- | :--- | :--- |
| 23603 | Jones | 413 | 1100 | 新泽西 |
| 24568 | Kerwin | 413 | 2000 | 新泽西 |
| 34589 | Larson | 642 | 1800 | 洛杉矶 |
| 35761 | Myers | 611 | 1400 | 奥兰多 |
| 47132 | Neumann | 413 | 9000 | 新泽西 |
| 78321 | Stephens | 611 | 8500 | 奥兰多 |

图 24.1 | Employee 表示例数据。

### 选择数据子集

数据库的不同用户通常对不同的数据以及数据之间的不同关系感兴趣。大多数用户只需要行和列的子集。查询指定从表中选择哪些数据子集。你使用 SQL 来定义查询。例如，你可能会从 Employee 表中选择数据，以创建一个显示每个部门位置的结果，并按部门编号递增顺序对数据进行排序。此结果如图 24.2 所示。SQL 在第 24.4 节中讨论。

| 部门 | 地点 |
| :--- | :--- |
| 413 | 新泽西 |
| 611 | 奥兰多 |
| 642 | 洛杉矶 |

图 24.2 | 来自 Employees 表的不同 Department 和 Location 数据。

## 24.3 图书数据库

我们在本章的图书数据库背景下介绍关系数据库，你将在多个示例中使用它。在讨论 SQL 之前，我们先讨论图书数据库的表。我们使用此数据库来介绍各种数据库概念，包括如何使用 SQL 从数据库获取信息和操作数据。我们提供一个创建数据库的脚本。你可以在本章的示例目录中找到该脚本。第 24.5 节解释了如何使用此脚本。

### Authors 表

数据库包含三个表：Authors、AuthorISBN 和 Titles。Authors 表（如图 24.3 所述）包含三列，用于维护每位作者的唯一 ID（编号、名和姓。图 24.4 包含 Authors 表的示例数据。

| 列 | 描述 |
| :--- | :--- |
| AuthorID | 数据库中作者的 ID 编号。在图书数据库中，此整数列定义为自增——对于插入到此表中的每一行，AuthorID 值会自动增加 1，以确保每行都有唯一的 AuthorID。此列代表表的主键。自增列也称为标识列。我们为该数据库提供的 SQL 脚本使用 SQL IDENTITY 关键字将 AuthorID 列标记为标识列。有关使用 IDENTITY 关键字和创建数据库的更多信息，请参阅 Java DB 开发者指南，网址为 http://docs.oracle.com/javadb/10.10.1.2//devguide/derbydev.pdf。 |
| FirstName LastName | 作者的名（字符串）。作者的姓（字符串）。 |

图 24.3 | 图书数据库中的 Authors 表。

| AuthorID | FirstName | LastName |
| :--- | :--- | :--- |
| 1 | Paul | Deitel |
| 2 | Harvey | Deitel |
| 3 | Abbey | Deitel |
| 4 | Dan | Quirk |
| 5 | Michael | Morgano |

图 24.4 | Authors 表的示例数据。

### Titles 表

如图 24.5 所述的 Titles 表包含四列，用于维护数据库中每本书的信息，包括其 ISBN、书名、版本号和版权年份。图 24.6 包含 Titles 表的数据。

| 列 | 描述 |
| :--- | :--- |
| ISBN | 书的 ISBN（字符串）。表的主键。ISBN 是“International Standard Book Number”的缩写——出版商用来给每本书分配唯一识别编号的编号方案。 |
| Title | 书名（字符串）。 |
| EditionNumber | 书的版本号（整数）。 |
| Copyright | 书的版权年份（字符串）。 |

图 24.5 | 图书数据库中的 Titles 表。

