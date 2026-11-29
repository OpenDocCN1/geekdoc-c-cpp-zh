
仍使用相同的 Orders 和 Returns 表，假设我们想查看既有订单又有退货的日期。实现这一点的语句如下：

```sql
SELECT
OrderDate AS 'Date'
FROM Orders
INTERSECT
SELECT
ReturnDate as 'Date'
FROM Returns
ORDER BY Date
```

结果如下：

| 日期 |
| --- |
| 2016-09-15 |

只显示一行，因为这是同时出现在 Orders 和 Returns 表中的唯一日期。

INTERSECT 运算符还有一个额外的变体，由 EXCEPT 运算符提供。INTERSECT 返回同时存在于两个集合中的数据，而 EXCEPT 返回存在于一个集合但不在另一个集合中的数据。因此，这处理了本章开头所述的第三种和第四种场景：

- 在集合 A 中但不在集合 B 中的数据
- 在集合 B 中但不在集合 A 中的数据

EXCEPT 的一般格式为：

```sql
SelectStatementOne
EXCEPT
SelectStatementTwo
ORDER BY columnList
```

该语句将显示在 *SelectStatementOne* 中但不在 *SelectStatementTwo* 中的数据。下面是一个示例：

```sql
SELECT
OrderDate AS 'Date'
FROM Orders
EXCEPT
SELECT
ReturnDate as 'Date'
FROM Returns
ORDER BY Date
```

结果如下：

| 日期 |
| --- |
| 2016-09-01 |
| 2016-09-02 |
| 2016-09-03 |

这些数据显示了下单日期，且这些日期当天没有发生退款。注意，2016-09-15 没有出现，因为该日期发生了退款。

> **数据库差异：MySQL 和 Oracle**
>
> MySQL 不支持 EXCEPT 运算符。
>
> Oracle 中等价于 EXCEPT 运算符的是 MINUS。

### 展望未来

本章展示了多种使用集合逻辑将多组 SELECT 语句组合成单个语句的方法。最常用的运算符是 UNION，它允许你组合两个不同集合中任一集合里的数据。因此，UNION 类似于 OR 运算符。UNION ALL 是 UNION 的一种变体，允许显示重复行。类似地，INTERSECT 运算符允许在数据同时存在于被组合的两个数据集合中时呈现该数据。INTERSECT 类似于 AND 运算符。最后，EXCEPT 运算符允许选择存在于一个集合但不在另一个集合中的数据。

我们的下一章“存储过程与参数”将展示如何将多条 SQL 语句保存在过程中，并在这些过程中使用参数，从而为 SQL 命令增加一定程度的通用性。我们还将讨论创建自己的自定义函数的可能性，并解释函数与存储过程的区别。与第 13 章“自连接与视图”中讨论的视图类似，存储过程和自定义函数是你可以在数据库中创建并存储的有用对象，以提供一些额外的完善和功能。

*本页有意留白*

## 16 存储过程与参数

### 引入的关键字

CREATE PROCEDURE • BEGIN • EXEC/CALL • ALTER PROCEDURE • DROP PROCEDURE

到目前为止，我们所有的数据检索都是通过单条 SQL 语句完成的。即使是上一章中看到的集合逻辑，也涉及将多个 SELECT 组合成单个语句。现在我们将讨论一个新场景，其中多条语句可以保存到一个称为 *存储过程* 的单个对象中。

从广义上讲，使用存储过程有两个一般原因：

- 将多条 SQL 语句保存在单个过程中
- 将参数与 SQL 语句结合使用

事实上，存储过程可以只包含单条 SQL 语句，并且不包含参数。但当存储过程包含多条语句或参数时，其真正价值就会显现出来。

存储过程这一主题相当复杂。在本文对该主题的简要回顾中，我们将重点概述第二个原因，即使用参数。这直接关系到如何最好地从数据库中检索数据的问题。正如我们将看到的，向 SELECT 语句添加参数的能力在日常使用中是一个非常实用的特性。

使用存储过程包含多条语句超出了本书的范围。基本上，在过程中存储多条语句的能力意味着你可以创建复杂逻辑，并在单个事务中一次性执行所有这些逻辑。例如，你可能有一个业务需求：接收客户订单，并在允许其进入系统之前快速评估它。这个过程可能涉及检查商品是否有库存、验证客户信用评级是否良好，以及初步估计商品何时可以发货。这种情况需要多条 SQL 语句，并添加一些逻辑来确定如果订单一切并非都正常时要返回何种消息。所有这些逻辑都可以放入单个存储过程中。这增强了整个系统的模块化。由于所有内容都在一个过程中，该逻辑可以从任何调用程序执行，并返回相同的结果。

### 创建存储过程

在深入了解如何使用存储过程的细节之前，让我们先介绍创建和维护存储过程的机制。语法在不同数据库之间差异很大。对于 Microsoft SQL Server，创建存储过程的一般格式为：

```sql
CREATE PROCEDURE ProcedureName
AS
OptionalParameterDeclarations
BEGIN
SQLStatements
END
```

CREATE PROCEDURE 关键字允许你发出单个命令来创建过程。过程本身可以包含任意数量的 SQL 语句，也可以包含参数声明。我们稍后将讨论参数声明语法。SQL 语句列在 BEGIN 和 END 关键字之间。

> **数据库差异：MySQL 和 Oracle**
>
> 在 MySQL 中创建存储过程的一般格式稍微复杂一些。MySQL 格式为：
>
> ```sql
> DELIMITER $$
> CREATE PROCEDURE ProcedureName ()
> BEGIN
> SQLStatements
> END$$
> DELIMITER ;
> ```
>
> MySQL 在执行多条语句时需要分隔符。普通分隔符是分号。上述代码的第一行临时将标准分隔符从分号改为两个美元符号。任何需要的参数都指定在 CREATE PROCEDURE 行的括号之间。然后，列在 BEGIN 和 END 关键字之间的每条 SQL 语句都必须在语句末尾有一个分号。美元符号写在 END 关键字之后，表示 CREATE PROCEDURE 命令已完成。最后，在末尾再放置一个 DELIMITER 语句，将分隔符改回分号。
>
> 在 Oracle 中创建存储过程的过程要复杂得多，超出了本书的范围。要在 Oracle 中为 SELECT 语句创建存储过程，必须首先创建一个称为 package 的对象。package 将包含两个基本组件：specification 和 body。specification 组件指定如何与 body 组件通信。body 组件包含 SQL 语句，这些语句是存储过程的核心。有关更多详细信息，请查阅 Oracle 在线文档。

下面是一个示例，说明如何创建可用于执行以下单条 SELECT 语句的存储过程：

```sql
SELECT *
FROM Customers
```

该过程将命名为 ProcedureOne。在 Microsoft SQL Server 中，创建该过程的语句为：

```sql
CREATE PROCEDURE ProcedureOne
AS
BEGIN
SELECT *
FROM Customers
END
```

> **数据库差异：MySQL**
>
> 在 MySQL 中，上一个示例将如下所示：
>
> ```sql
> DELIMITER $$
> CREATE PROCEDURE ProcedureOne ()
> BEGIN
> SELECT *
> FROM Customers;
> END$$
> DELIMITER ;
> ```

请记住，创建存储过程不会执行任何操作。它只是创建该过程，以便稍后执行。与表和视图一样，该过程将在你的数据库管理工具中可见，允许你查看其内容。

### 存储过程中的参数

到目前为止，我们看到的所有 SELECT 语句都具有一定的静态性，因为它们是按照一种特定方式编写来检索数据的。向 SELECT 语句添加参数的能力提供了大得多的灵活性。

SQL 语句中的术语 *参数* 类似于其他计算机语言中使用的术语 *变量*。参数基本上是由调用程序传递给 SQL 语句的值。它可以具有用户在调用时指定的任何值。

从一个简单的例子开始，假设我们有一个从 Customers 表检索数据的 SELECT 语句。我们不想选择所有客户，而是希望 SELECT 仅检索一个特定 CustomerID 编号的数据。然而，我们不想将编号直接编码在 SELECT 语句中。我们希望 SELECT 足够通用，可以接受任何提供的 CustomerID 编号，然后使用该值执行。不带任何参数的 SELECT 语句很简单：

```sql
SELECT *
FROM Customers
```
