

## 子查询

既然你已经了解了如何在连接查询中合并两个或多个表，现在请将注意力转向另一种称为子查询的复杂查询类型。子查询是嵌套在另一个查询表达式中的查询表达式。其目的是让内部查询生成单个值或多个值，然后将其传递给外部查询进行处理。你可以通过将 SELECT 语句嵌入到外部查询的 SELECT 语句、INSERT 语句、DELETE 语句或 HAVING 子句的 WHERE 子句中来实现这一点。

注意：应避免嵌套超过两层的子查询，因为这会引入概念和处理上的复杂性。

典型的子查询由一个（内部）查询组合在另一个（外部或主）查询的谓词中。处理时，内部查询会向外部查询传递一个布尔值：如果子查询返回至少一行，则为 True；如果子查询未返回任何行，则为 False。内部查询的结果存储在临时结果表中，并作为主查询的输入。我们对子查询的探讨将涉及将其与比较运算符、IN 谓词以及 ANY 和 ALL 关键字一起使用，并将以一种称为相关子查询的特殊子查询类型结束。

## 子查询的替代方法

子查询是一种非常有用的结构，尤其是当需要关联多个表中的信息时。不幸的是，子查询并不总是容易构建，甚至可能更难理解。因此，在使用子查询构建每个表关系之前，请仔细考虑你的选择。

当所有信息都在单个表中可用时，可能只需构建一个简单查询。假设你想生成一份包含 Global Comm Corp 发票信息的报告。进一步假设你知道 Global Comm Corp 的特定制造商编号。知道这一点意味着你不必进入 MANUFACTURERS 表来查找它。在下一个示例中，构建了一个简单查询以从 INVOICE 表中检索所有发票信息。

### 简单查询

```
PROC SQL;
SELECT *
FROM INVOICE
WHERE manunum = 210;
QUIT;
```

### 结果

| 发票编号 | 制造商编号 | 客户编号 | 发票数量 - 已售单位 | 发票单价 | 产品编号 |
|---|---|---|---|---|---|
| 1003 | 210 | 101 | 7 | $245.00 | 2101 |

但是，如果所有信息都不在单个表中呢？如果不知道 Global Comm Corp 的制造商编号呢？如前所示，连接可以像子查询一样轻松构建。一些用户更喜欢连接而不是子查询，因为连接可能更容易理解和维护。事实上，连接通常比子查询性能更好。在下一个示例中，不知道 Global Comm Corp 的制造商编号。因此，需要一个简单的内连接来从 MANUFACTURERS 和 INVOICE 表中检索 Global Comm Corp 的所有相关行。

### 简单连接

```
PROC SQL;
   SELECT M.manunum, M.manuname, I.invnum,
          I.invqty, I.invprice
   FROM MANUFACTURERS M, INVOICE I
   WHERE M.manunum = I.manunum AND
         M.manuname = 'Global Comm Corp';
QUIT;
```

### 结果

| 制造商编号 | 制造商名称 | 发票编号 | 发票数量 - 已售单位 | 发票单价 |
|---|---|---|---|---|
| 210 | Global Comm Corp | 1003 | 7 | $245.00 |

## 使用子查询传递单个值

让我们看看如何构建子查询以提供与连接相同的结果。与之前一样，假设你想提取制造商 Global Comm Corp 的所有发票，但只知道制造商（或至少名称的一部分），而不知道制造商编号（MANUNUM）。以下子查询在其外部查询的 WHERE 子句中使用 =（等号）来完成此操作。

由于不知道制造商编号，因此构建了一个子查询，首先在 MANUFACTURERS 表中搜索制造商。实际上，子查询方法比之前的查询方法更通用，因为它不需要唯一的制造商编号，而制造商编号通常比制造商名称更难记住。它还允许即使给定制造商的制造商编号发生变化，也能进行快速搜索。

执行整个查询时，SQL 首先评估外部查询 WHERE 子句中的内部查询（或子查询）。它以与独立查询相同的方式执行内部查询。它搜索 MANUFACTURERS 表中任何制造商名称等于字符串 Global Comm Corp 的行，然后提取该行的 MANUNUM 值。然后，SQL 将内部查询中推导出的 MANUNUM 值 210 替换到主查询（外部查询）的谓词中。由于这种替换，SQL 查询看起来与之前提到的查询相同。

### SQL 代码

```
PROC SQL FEEDBACK;
SELECT invnum, INVOICE.manunum, custnum, invqty, invprice, prodnum
FROM INVOICE,
(SELECT manunum
FROM MANUFACTURERS
WHERE manuname = 'Global Comm Corp')
WHERE INVOICE.manunum = MANUFACTURERS.manunum;
QUIT;
```

### 内部查询的结果

```
PROC SQL;
SELECT *
FROM INVOICE
WHERE manunum = 210;
QUIT;
```

- PROC SQL 在外部查询的 WHERE 子句中评估内部查询，以搜索制造商 Global Comm Corp 的制造商编号。
- 替换内部查询中推导出的制造商编号值后，生成的查询计算结果为单个值，然后作为主（外部）查询执行。

### 结果

| 发票编号 | 制造商编号 | 客户编号 | 发票数量 - 已售单位 | 发票单价 | 产品编号 |
|---|---|---|---|---|---|
| 1003 | 210 | 101 | 7 | $245.00 | 2101 |

让我们看看另一个子查询。假设你想从 INVOICE 表中检索制造 Dream Machine 工作站的制造商的发票。以下子查询（内部查询）提取与 Dream Machine 关联的产品编号（PRODNUM），并将单个值传递给外部查询进行处理。

### SQL 代码

```
PROC SQL FEEDBACK;
SELECT invnum, manunum, custnum, invqty, invprice,
       INVOICE.prodnum
FROM INVOICE,
(SELECT prodnum
 FROM PRODUCTS
 WHERE prodname LIKE 'Dream%') ;
QUIT;
```

### 内部查询的结果

```
PROC SQL;
SELECT *
FROM INVOICE
WHERE prodnum = 1110;
QUIT;
```

- 1. PROC SQL 在外部查询的 WHERE 子句中评估内部查询，以搜索 Dream Machine 产品的产品编号。
- 2. 替换推导出的产品编号值后，生成的内部查询计算结果为单个值，然后作为主（外部）查询执行。

### 结果

| 发票编号 | 制造商编号 | 客户编号 | 发票数量 - 已售单位 | 发票单价 | 产品编号 |
|---|---|---|---|---|---|
| 1004 | 111 | 501 | 3 | $9,600.00 | 1110 |

幸运的是，前一个示例中的子查询只将一行或一个值传递给主（外部）查询。如果它从 PRODUCTS 表返回了多个值，SQL 过程将无法将条件评估为真或假，并且会在外部查询中产生错误。让我们看看另一个示例，其中子查询返回了多个值。

在下一个示例中，内部查询返回了多行，使得主查询无法评估为真或假。结果是产生错误，子查询不执行。一般来说，最好避免在子查询表达式中使用 =（等号）和其他比较运算符（<、>、<=、>= 和 <>），除非你事先知道子查询的结果是只有一行数据的表（尽管这可能并不总是事先可知）。在本章的“使用子查询传递多行”部分中，你将看到通过使用 IN 谓词来缓解此问题。

