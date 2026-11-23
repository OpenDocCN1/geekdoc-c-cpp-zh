

## SAS 日志结果

```
PROC PRINT DATA=INVENTORY_VIEW N NOBS UNIFORM;
TITLE1 'Inventory Detail Listing';
TITLE2 'Demonstration of a View used in a Procedure';
format AverageAmount dollar10.2;
RUN;
NOTE: There were 7 observations read from the dataset WORK.INVENTORY.
NOTE: There were 7 observations read from the dataset WORK.INVENTORY_VIEW.
NOTE: PROCEDURE PRINT used:
      real time           0.04 seconds
```

## 结果

## 库存详细列表

## 在 PROC PRINT 中使用视图的演示

| prodnum | invenqty | invenvcst | AverageAmount |
|---|---|---|---|
| 1110 | 20 | $45,000.00 | $2,250.00 |
| 1700 | 10 | $28,000.00 | $2,800.00 |
| 5001 | 5 | $1,000.00 | $200.00 |
| 5002 | 3 | $900.00 | $300.00 |
| 5003 | 10 | $2,000.00 | $200.00 |
| 5004 | 20 | $1,400.00 | $70.00 |
| 5001 | 2 | $1,200.00 | $600.00 |
| | | N = 7 | |

## 视图和 DATA 步骤

如您已经看到，视图可以作为 SAS 过程的输入，就像数据集一样。您现在将看到，视图是一种多功能组件，也可以在 DATA 步骤中使用。这为您提供了一种受控的方式，在自定义报告程序中使用视图来访问数据表。下一个示例将 INVENTORY_VIEW 视图作为 DATA 步骤的输入，就像它是一个 SAS 基础表一样。请注意，KEEP= 数据集选项仅从 INVENTORY_VIEW 视图中读取两个变量。

## SAS 代码

```
OPTIONS FORMCHAR="|----|+|---+=|-/\<>*";
DATA NULL;
SET INVENTORY_VIEW (KEEP=PRODNUM AVERAGEAMOUNT);
FILE PRINT HEADER=H1;
PUT @10 PRODNUM
    @30 AVERAGEAMOUNT DOLLAR10.2;
RETURN;
H1: PUT @9 'Using a View in a DATA Step'
    // @5 'Product Number'
    @26 'Average Amount';
RETURN;
RUN;
```

## SAS 日志结果

```
OPTIONS FORMCHAR="|----|+|---+=|-/\<>*";
DATA NULL;
SET INVENTORY_VIEW (KEEP=PRODNUM AVERAGEAMOUNT);
FILE PRINT HEADER=H1;
PUT @10 PRODNUM
    @30 AVERAGEAMOUNT DOLLAR10.2;
RETURN;
H1: PUT @9 'Using a View in a DATA Step'
    // @5 'Product Number'
    @26 'Average Amount';
RETURN;
RUN;
NOTE: 11 lines were written to file PRINT.
NOTE: There were 7 observations read from the dataset WORK.INVENTORY.
NOTE: THERE WERE 7 observations read from the dataset WORK.INVENTORY_VIEW.
NOTE: DATA statement used:
      real time           0.00 seconds
```

## 输出

| 产品编号 | 平均金额 |
| --- | --- |
| 1110 | $2,250.00 |
| 1700 | $2,800.00 |
| 5001 | $200.00 |
| 5002 | $300.00 |
| 5003 | $200.00 |
| 5004 | $70.00 |
| 5001 | $600.00 |

## 消除冗余

当两个或多个用户希望以不同方式查看相同数据时，通常会发生数据冗余。为防止冗余，组织应创建和维护主数据库环境，而不是在其用户社区中传播一个或多个数据子集。后者方法创建的环境不仅对组织有问题，对其用户和客户也是如此。

视图提供了一种消除或至少减少数据冗余程度的方法。与其让相同数据以多种形式存在，不如视图为所有人创建一个虚拟且可共享的数据库环境。与访问和报告过时信息以及表和程序变更控制相关的问题都被消除了。

## 限制数据访问—安全性

随着数据安全问题对全球组织变得越来越重要，视图在控制或限制对敏感信息的访问方面提供了一种强大的替代方案。视图（如同表）可以防止未经授权的用户访问数据的敏感部分。这一点很重要，因为安全漏洞不仅对组织的数据资源构成巨大风险，也对客户构成风险。

可以构建视图以显示与底层基表中实际存在的数据不同的数据视图。可以显示特定列，而隐藏其他列。这有助于防止薪水、医疗或信用卡数据等敏感信息落入错误之手。或者，视图可以包含带有任意复杂程度的 WHERE 子句，以限制一组用户看到的行，同时隐藏其他行。在下一个示例中，创建了一个名为 SOFTWARE_PRODUCTS_VIEW 的视图，它显示原始表中的所有列，但不包括产品成本（PRODCOST）列，并从 PRODUCTS 表中限制除“软件”以外的所有行。

## SQL 代码

```
PROC SQL;
    CREATE VIEW SOFTWARE_PRODUCTS_VIEW AS
    SELECT prodnum, prodname, manunum, prodtype
    FROM PRODUCTS
    WHERE UPCASE(PRODTYPE) IN ('SOFTWARE');
QUIT;
```

## SAS 日志结果

```
PROC SQL;
CREATE VIEW SOFTWARE_PRODUCTS_VIEW AS
SELECT prodnum, prodname, manunum, prodtype
FROM PRODUCTS
WHERE UPCASE(PRODTYPE) IN ('SOFTWARE');
NOTE: SQL WORK view SOFTWARE_PRODUCTS_VIEW has been defined.
NOTE: PROCEDURE SQL used:
      real time      0.17 seconds
QUIT;
```

SOFTWARE_PRODUCTS_VIEW 视图的功能就像它是一个基表一样，尽管它不包含任何数据行。除了产品成本（PRODCOST）列之外的所有其他列都从 PRODUCTS 表中的选定列继承而来。视图确定从底层表中处理哪些列和行，并且（可选地）引用视图的 SELECT 查询可以在处理过程中提供其他条件。在下一个示例中，视图 SOFTWARE_PRODUCTS_VIEW 在 SELECT 查询中被引用，并按产品名称（PRODNAME）升序排列。

## SQL 代码

```
PROC SQL;
   SELECT *
   FROM SOFTWARE_PRODUCTS_VIEW
   ORDER BY prodname;
QUIT;
```

## 结果

| 产品编号 | 产品名称 | 制造商编号 | 产品类型 |
|---|---|---|---|
| 5002 | Database Software | 500 | Software |
| 5004 | Graphics Software | 500 | Software |
| 5001 | Spreadsheet Software | 500 | Software |
| 5003 | Wordprocessor Software | 500 | Software |

## 隐藏逻辑复杂性

因为多向表连接、子查询或难以理解的数据关系等复杂逻辑结构可能超出您所在地区其他员工的技能范围，您可能希望构建或自定义视图，以便其他人可以轻松访问信息。下一个示例说明如何构建包含双向连接的复杂查询并将其保存为视图，以简化其他用户的使用。

## SQL 代码

```
PROC SQL;
CREATE VIEW PROD_MANF_VIEW AS
SELECT DISTINCT SUM(prodcost) FORMAT=DOLLAR10.2,
M.manuname,
M.manunum
FROM PRODUCTS AS P, MANUFACTURERS AS M
WHERE P.manunum = M.manunum AND
M.manuname = 'KPL Enterprises';
QUIT;
```

## SAS 日志结果

```
PROC SQL;
CREATE VIEW PROD_MANF_VIEW AS
SELECT DISTINCT SUM(prodcost) FORMAT=DOLLAR10.2,
M.manuname,
M.manunum
FROM PRODUCTS AS P, MANUFACTURERS AS M
WHERE P.manunum = M.manunum AND
M.manuname = 'KPL Enterprises';
NOTE: SQL view WORK.PROD_MANF_VIEW has been defined.
QUIT;
NOTE: PROCEDURE SQL used:
real time 0.00 seconds
```

在下一个示例中，PROD_MANF_VIEW 仅在 SELECT 查询中被引用。因为视图的 SELECT 语句使用汇总函数引用产品成本（PRODCOST）列，但不包含 GROUP BY 子句，所以 SAS 日志中会出现注释“查询要求将汇总统计信息重新合并回原始数据”。这种情况会导致在处理的表格中，对每一行都计算并重新合并求和值。

## SQL 代码

```
PROC SQL;
SELECT *
FROM PROD_MANF_VIEW;
QUIT;
```

## SAS 日志结果

```
PROC SQL;
SELECT *
FROM PROD_MANF_VIEW;
NOTE: The query requires remerging summary statistics back with the
      original data.
QUIT;
NOTE: PROCEDURE SQL used:
      real time           0.05 seconds
```

## 结果

| | 制造商编号 | 制造商名称 |
|---|---|---|
| $1,296.00 | 500 | KPL Enterprises |

## 嵌套视图

视图的一个重要特性是它们可以基于其他视图。这称为 *嵌套*。一个视图可以访问通过另一个视图传递的数据。事实上，可以定义的视图层数没有限制。因此，视图可以是程序员检索信息的一种非常方便且灵活的方式。尽管可以嵌套的视图数量几乎无限，但程序员应谨慎避免过度嵌套视图。尤其是当视图构建了多层时，可能会导致性能相关和维护相关的问题。

要了解视图如何基于其他视图，将创建两个视图——一个引用 PRODUCTS 表的视图和另一个引用 INVOICE 表的视图。在第一个示例中，WORKSTATION_PRODUCTS_VIEW 仅包括与工作站相关的产品，并排除制造商编号。该视图生成如下所示的结果。

## SQL 代码

```
PROC SQL;
CREATE VIEW WORKSTATION_PRODUCTS_VIEW AS
SELECT PRODNUM, PRODNAME, PRODTYPE, PRODCOST
FROM PRODUCTS
WHERE UPCASE(PRODTYPE)="WORKSTATION";
QUIT;
```

