
希望了解每个产品类别中最便宜产品的信息。但与之前按产品类型自动将结果升序排列不同，现在将按每个产品类型中最便宜产品的升序显示结果。

### SQL Code

```
PROC SQL;
   SELECT prodtype,
          MIN(prodcost) AS Cheapest
          FORMAT=dollar9.2 Label='Least Expensive'
   FROM PRODUCTS
   GROUP BY prodtype
   ORDER BY cheapest;
QUIT;
```

### Results

| 产品类型 | 最便宜 |
| :--- | :--- |
| 电话 | $35.00 |
| 软件 | $299.00 |
| 工作站 | $3,200.00 |
| 笔记本电脑 | $3,400.00 |

## 使用 HAVING 子句对分组进行子集化

在处理数据分组时，对汇总行（或分组）的数据进行子集化通常很有用。这样，汇总数据可以一次按一个组进行过滤，而不是一次按一行进行过滤。SQL 提供了一种使用 GROUP BY 子句和 HAVING 子句对数据分组进行子集化（或过滤）的便捷方法。HAVING 子句是可选的，但当指定时，它与 GROUP BY 子句结合使用。

HAVING 子句与 WHERE 子句相似，因为它指定了结果要成为子集一部分必须满足的条件。它与 WHERE 子句的区别在于，它可以引用每个组的所有观察值汇总后，由汇总函数得出的结果。基于 HAVING 子句评估为 true 的组将被保留，而评估为 false 的组将自动从考虑中移除。

假设您想从 PRODUCTS 表中仅识别平均成本低于 $400.00 的产品分组。您的第一反应可能是在 WHERE 子句中使用汇总函数。但这无效，因为 WHERE 子句限制所选行的数量。相比之下，HAVING 子句限制所选组的数量，并且始终在 GROUP BY 子句之后执行。对于已经熟悉第 7 章“编写复杂查询”中讨论的子查询的人来说，您也可以将问题作为复杂查询来处理。但是，使用 GROUP BY 子句和 HAVING 子句识别和选择所需产品组有一种更简单、更直接的方法，如下所示。

### SQL Code

```
PROC SQL;
SELECT prodtype,
       AVG(prodcost)
       FORMAT=DOLLAR9.2 LABEL='Average Product Cost'
FROM PRODUCTS
GROUP BY prodtype
HAVING AVG(prodcost) <= 400.00;

QUIT;
```

### Results

| 产品类型 | 平均产品成本 |
|---|---|
| 电话 | $113.33 |
| 软件 | $324.00 |

为了进一步说明 GROUP BY 子句和 HAVING 子句，假设您有 $400.00 的支出限额，并希望从 PRODUCTS 表中识别每个产品分组内最便宜的产品。下一个示例仅返回支出限额在 $400.00 以内的产品类型，如下所示。

### SQL Code

```
PROC SQL;
SELECT prodtype,
       MIN(prodcost) AS Cheapest
       FORMAT=DOLLAR9.2 LABEL='Least Expensive'
FROM PRODUCTS
GROUP BY prodtype
HAVING Cheapest <= 400.00;

QUIT;
```

### Results

SAS 系统

| 产品类型 | 最便宜 |
|---|---|
| 电话 | $35.00 |
| 软件 | $299.00 |

当 WHERE 子句、GROUP BY 子句和 HAVING 子句在 SELECT 语句中一起使用时，WHERE 子句首先被处理。然后，WHERE 子句返回的行根据 GROUP BY 子句进行分组。最后，在生成结果之前，将 HAVING 子句中指定的条件应用于各组。下一个示例返回支出限额在 $400.00 以内的软件和硬件产品类型。

### SQL Code

```
PROC SQL;
   SELECT prodtype,
      AVG(prodcost) AS Average_Product_Cost
      FORMAT=dollar12.2
   FROM PRODUCTS
   WHERE prodtype IN ('Software', 'Hardware')
   GROUP BY prodtype
   HAVING Average_Product_Cost < 400;
QUIT;
```

### Results

SAS 系统

| 产品类型 | 平均产品成本 |
|---|---|
| 软件 | $324.00 |

## 使用输出传递系统格式化输出

SAS 为用户提供了一种在列表文件中查看输出的熟悉且自动的方式。虽然易于使用，但在创建美观的输出时，它并不十分灵活。SAS 输出传递系统 (ODS) 通过控制输出的访问和格式化方式，提供了多种格式化输出的方法。ODS 提供了许多输出格式，包括传统的 SAS 等宽字体（即列表）。

ODS 首先在版本 7 中引入，作为改进传统 SAS 输出外观的一种方式。它使无需将输出导入 Microsoft Word 等文字处理器即可生成高质量的输出。从那以后，SAS 用户可以利用许多额外的输出格式化功能和选项。使用 ODS，用户有一种强大且简单的方法来创建和访问格式化的过程和 DATA 步骤输出。

### ODS 与输出格式

ODS 语句被归类为全局语句，并由 SAS 立即处理。借助内置格式引擎（称为输出目标），ODS 使用特殊格式和布局准备输出。图 3.1 说明了可以使用 ODS 生成的输出类型。

### 图 3-1：ODS 输出目标

![](img/35fc29006f7296688c128c185681e324_135_0.png)

PROC 步骤和 DATA 步骤将输出作为输出对象生成到任何和所有打开的目标。输出目标控制在步骤期间或直到指定另一个 ODS 语句之前启用哪个格式引擎。一个或多个输出目标可以同时打开。当目标打开时，一个或多个输出对象可以发送到它。相反，当目标关闭时，输出对象不会发送到目标。

有几本非常好的 ODS 书籍可供进一步研究这一令人兴奋的设施，包括《输出传递系统：基础与进阶》（Output Delivery System: The Basics and Beyond，作者 Lauren Haworth、Cynthia L. Zender 和 Michele Burlew）以及《使用输出传递系统快速获得结果》（Quick Results with the Output Delivery System，作者 Sunil Kumar Gupta）。

### 将输出发送到 SAS 数据集

SQL 过程生成的输出也可以用作另一供应商 SQL 过程或 DATA 步骤的输入。ODS 提供了一种创建 SAS 结果表的简单且一致的替代方法。对于已经熟悉 ODS 的用户，这种方法包括在 ODS 语句中指定 OUTPUT 目标的简单过程。对于偏好更传统 ANSI SQL 方法的用户，CREATE TABLE 语句（有关更多详细信息，请参见第 5 章“创建、填充和删除表”）将是首选方法。无论您最终使用哪种方法，创建 SAS 输出表的优势都是所有 SAS 用户都应该熟悉的一项实用功能。

虽然 CREATE TABLE 语句是在 PROC SQL 中创建表的标准方法，但也可以指定 ODS OUTPUT 语句来生成表。使用 ODS OUTPUT 语句，结果表是一个由一行或多行和一列或多列组成的矩形结构。在此示例中，SQL 过程的结果存储在对象 SQL_Results 中，然后使用 ODS OUTPUT 目标发送到数据集 SQL_DATA。生成的数据集使用 VIEWTABLE 显示。

### SQL Code

```
ODS LISTING CLOSE;
ODS OUTPUT SQL_Results = SQL_DATA;

PROC SQL;
TITLE1 'Delivering Output to a Data Set';
SELECT prodname, prodtype, prodcost, prodnum
FROM PRODUCTS
ORDER BY prodtype;

QUIT;

ODS OUTPUT CLOSE;
ODS LISTING;
```

### Results

|   | 产品名称 | 产品类型 | 产品成本 | 产品编号 |
|---|---|---|---|---|
| 1 | 旅行笔记本电脑 | 笔记本电脑 | $3,400.00 | 1700 |
| 2 | 办公电话 | 电话 | $130.00 | 2200 |
| 3 | 数字手机 | 电话 | $175.00 | 2102 |
| 4 | 模拟手机 | 电话 | $35.00 | 2101 |
| 5 | 电子表格软件 | 软件 | $299.00 | 5001 |
| 6 | 图形软件 | 软件 | $299.00 | 5004 |
| 7 | 文字处理软件 | 软件 | $299.00 | 5003 |
| 8 | 数据库软件 | 软件 | $399.00 | 5002 |
| 9 | 梦想机器 | 工作站 | $3,200.00 | 1110 |
| 10 | 商务机器 | 工作站 | $3,300.00 | 1200 |

### 将输出转换为富文本格式

富文本格式 (RTF) 是包含表示特殊格式属性的代码的文本。虽然它最常与文字处理程序在复制和粘贴操作期间读取和创建封装文本字体及高亮属性的功能相关联，但 ODS RTF 目标允许 SAS 生成的输出打包为 RTF。这使您可以生成可共享的输出。

下一个示例说明了如何使用 RTF 格式引擎将 SQL 输出发送到外部 RTF 文件。首先，关闭默认的列表目标，然后打开 RTF 格式引擎，并指定外部文件目标，SQL 结果将被路由到该目标。SQL 过程执行后，关闭 RTF 目标并打开默认的列表目标。

注意：打开 RTF 文件会自动调用系统的默认文字处理器并显示文件内容。

### SQL Code

```
ODS LISTING CLOSE;
ODS RTF FILE='c:\SQL_Results.rtf';

PROC SQL;
TITLE1 "Delivering Output to Rich Text Format";
SELECT prodname, prodtype, prodcost, prodnum
FROM PRODUCTS
ORDER BY prodtype;

QUIT;

ODS RTF CLOSE;
ODS LISTING;
```
