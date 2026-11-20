
bank-account-transfer 讨论中，如果无法将存款存入目标账户，则事务将回滚。

Java 通过接口 Connection 的方法提供事务处理。方法 setAutoCommit 指定每条 SQL 语句在完成后是否提交（true 参数），或者是否应将多条 SQL 语句分组为一个事务（false 参数）。如果 setAutoCommit 的参数为 false，则程序必须在事务的最后一条 SQL 语句后调用 Connection 方法 commit（将更改提交到数据库）或 Connection 方法 rollback（将数据库恢复到事务之前的状态）。接口 Connection 还提供方法 getAutoCommit 以确定 Connection 的自动提交状态。

## 24.12 总结

在本章中，你学习了基本的数据库概念、如何使用 SQL 查询和操作数据库中的数据，以及如何使用 JDBC 让 Java 应用程序与 Java DB 数据库交互。你学习了 SQL 命令 SELECT、INSERT、UPDATE 和 DELETE，以及 WHERE、ORDER BY 和 INNER JOIN 等子句。

你通过使用预定义的 SQL 脚本在 Java DB 中创建和配置了数据库。你学习了获取到数据库的 Connection、创建用于与数据库数据交互的 Statement、执行语句并处理结果的步骤。你通过 SwingNode 将 Swing JTable 组件集成到 JavaFX GUI 中，并使用 TableModel 将 ResultSet 数据绑定到 JTable。

接下来，你使用 RowSet 简化了连接到数据库和创建语句的过程。你使用 PreparedStatements 创建预编译的 SQL 语句。我们还概述了 CallableStatements 和事务处理。在下一章中，你将学习 JShell——Java 9 的 REPL（读取-求值-打印循环），它使你能够快速探索、发现和尝试 Java 语言和 API 特性。

## 摘要

### 第 24.1 节 简介

- 数据库（第 1103 页）是数据的集成集合。数据库管理系统（DBMS；第 1103 页）提供存储、组织、检索和修改数据的机制。
- 当今最流行的数据库管理系统是关系数据库（第 1103 页）系统。
- SQL（第 1103 页）是用于查询（第 1103 页）和操作关系数据的国际标准语言。
- Java 程序使用 Java Database Connectivity（JDBC™）API 与数据库交互——该软件促进数据库管理系统与程序之间的通信。
- JDBC 驱动程序（第 1104 页）使 Java 应用程序能够连接到特定 DBMS 中的数据库，并允许你检索和操作数据库数据。

### 第 24.2 节 关系数据库

- 关系数据库（第 1104 页）在表（第 1104 页）中存储数据。表由行（第 1104 页）组成，行由存储值的列组成。
- 表的主键（第 1104 页）在每一行中都具有唯一值。
- 表的每个列（第 1104 页）代表不同的属性。

### 第 24.4.3 节 books 数据库

- 主键可以由多个列组成。
- 标识列是 SQL 标准中表示自增（第 1106 页）列的方式。SQL IDENTITY 关键字（第 1106 页）将列标记为标识列。
- 外键是表中必须与另一张表的主键列匹配的列。这称为参照完整性规则（第 1107 页）。
- 表之间的一对多关系（第 1108 页）表示一个表中的一行可以在另一个表中有多个相关行。
- 每一行必须具有主键值，且该值在表中必须唯一。这称为实体完整性规则（第 1108 页）。
- 外键使多个表中的信息可以连接在一起。主键与其对应的外键之间存在一对多关系。

### 第 24.4.1 节 基本 SELECT 查询

- 查询的基本形式（第 1110 页）是

```
SELECT * FROM tableName
```

其中星号（*：第 1110 页）表示应选择 tableName 的所有列，而 tableName 指定数据库中将检索行的表。
- 要检索特定列，请用逗号分隔的列名列表替换 *。

### 第 24.4.2 节 WHERE 子句

- 查询中的可选 WHERE 子句（第 1110 页）指定查询的选择条件。带有选择条件的查询的基本形式（第 1110 页）是

```
SELECT columnName1, columnName2, ... FROM tableName WHERE criteria
```

- WHERE 子句可以包含运算符 <、>、<=、>=、<>，而 LIKE（第 1111 页）用于使用通配符百分号（%）和下划线（_）进行字符串模式匹配（第 1111 页）。
- 模式中的百分字符（%；第 1111 页）表示匹配模式的字符串可以在模式中百分字符的位置处有零个或多个字符。
- 模式字符串中的下划线（_；第 1111 页）表示模式中该位置处的单个字符。

### 第 24.4.3 节 ORDER BY 子句

- 查询结果可以使用 ORDER BY 子句（第 1112 页）进行排序。ORDER BY 子句的最简单形式是

```
SELECT columnName1, columnName2, ... FROM tableName ORDER BY column ASC
SELECT columnName1, columnName2, ... FROM tableName ORDER BY column DESC
```

其中 ASC 指定升序，DESC 指定降序，column 指定排序所依据的列。默认排序顺序为升序，因此 ASC 是可选的。
- 可以使用形式为 ORDER BY column1 sortingOrder1, column2 sortingOrder2, ... 的 ORDER BY 子句对多个列进行排序。
- WHERE 和 ORDER BY 子句可以组合在一个查询中。如果使用，ORDER BY 必须是查询中的最后一个子句。

### 第 24.4.4 节 合并多个表的数据：INNER JOIN

- INNER JOIN（第 1114 页）通过匹配表中共有列中的值来合并两个表的行。INNER JOIN 运算符的基本形式为：

```
SELECT columnName1, columnName2, ...
FROM table1
INNER JOIN table2
ON table1.columnName = table2.columnName
```

ON 子句（第 1114 页）指定每个表中用于确定哪些行被连接的列。如果 SQL 语句使用来自多个表的同名列，则必须通过在列名前加上表名和点号（.）来完全限定（第 1115 页）列名。

### 第 24.4.5 节 INSERT 语句

- INSERT 语句（第 1115 页）将新行插入表中。此语句的基本形式是

```
INSERT INTO tableName (columnName1, columnName2, ..., columnNameN)
VALUES (value1, value2, ..., valueN)
```

其中 tableName 是要插入行的表。tableName 后跟括号内的逗号分隔列名列表。列名列表后跟 SQL 关键字 VALUES（第 1116 页）和括号内的逗号分隔值列表。
- SQL 使用单引号（'）来界定字符串。要在 SQL 中指定包含单引号的字符串，请用另一个单引号转义单引号（即，''）。

### 第 24.4.6 节 UPDATE 语句

- UPDATE 语句（第 1116 页）修改表中的数据。UPDATE 语句的基本形式是

```
UPDATE tableName
SET columnName1 = value1, columnName2 = value2, ..., columnNameN = valueN
WHERE criteria
```

其中 tableName 是要更新的表。关键字 SET（第 1117 页）后跟逗号分隔的 columnName = value 对列表。可选的 WHERE 子句确定要更新哪些行。

### 第 24.4.7 节 DELETE 语句

- DELETE 语句（第 1117 页）从表中删除行。DELETE 语句的最简单形式是

```
DELETE FROM tableName WHERE criteria
```

其中 tableName 是要从中删除行（或多行）的表。可选的 WHERE 条件确定要删除哪些行。如果省略此子句，则删除表的所有行。

### 第 24.5 节 设置 Java DB 数据库

- Oracle 的纯 Java 数据库 Java DB（第 1118 页）随 JDK 一起安装在 Windows、macOS 和 Linux 上。
- Java DB 既有嵌入式版本，也有网络版本。
- Java DB 软件位于 JDK 安装目录的 db 子目录中。
- Java DB 随附多个文件，可用于配置和运行它。在从命令窗口执行这些文件之前，必须将环境变量 JAVA_HOME 设置为指向 JDK 的精确安装目录。
