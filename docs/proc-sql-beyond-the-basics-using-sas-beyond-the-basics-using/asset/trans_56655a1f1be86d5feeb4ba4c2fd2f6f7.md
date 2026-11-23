

## SQL 代码

```
PROC SQL;
SELECT *
FROM PRODUCTS
WHERE prodcost < 300.00 OR
      protype = "Workstation";
QUIT;
```

## 结果

| 产品编号 | 产品名称 | 制造商编号 | 产品类型 | 产品成本 |
|---|---|---|---|---|
| 1110 | Dream Machine | 111 | 工作站 | $3,200.00 |
| 1200 | Business Machine | 120 | 工作站 | $3,300.00 |
| 2101 | Analog Cell Phone | 210 | 电话 | $35.00 |
| 2102 | Digital Cell Phone | 210 | 电话 | $175.00 |
| 2200 | Office Phone | 220 | 电话 | $130.00 |
| 5001 | Spreadsheet Software | 500 | 软件 | $299.00 |
| 5003 | Wordprocessor Software | 500 | 软件 | $299.00 |
| 5004 | Graphics Software | 500 | 软件 | $299.00 |

在下一个示例中，指定了 UNION 运算符以合并两个查询的结果。

## SQL 代码

```
PROC SQL;
SELECT *
FROM PRODUCTS
WHERE prodcost < 300.00
UNION
SELECT *
FROM PRODUCTS
WHERE protype = 'Workstation';
QUIT;
```

UNION 运算符合并两个查询的结果。

## 结果

| 产品编号 | 产品名称 | 制造商编号 | 产品类型 | 产品成本 |
| :--- | :--- | :--- | :--- | :--- |
| 1110 | Dream Machine | 111 | 工作站 | $3,200.00 |
| 1200 | Business Machine | 120 | 工作站 | $3,300.00 |
| 2101 | Analog Cell Phone | 210 | 电话 | $35.00 |
| 2102 | Digital Cell Phone | 210 | 电话 | $175.00 |
| 2200 | Office Phone | 220 | 电话 | $130.00 |
| 5001 | Spreadsheet Software | 500 | 软件 | $299.00 |
| 5003 | Wordprocessor Software | 500 | 软件 | $299.00 |
| 5004 | Graphics Software | 500 | 软件 | $299.00 |

## 连接两个查询的行

OUTER UNION 运算符连接两个查询的结果。与 DATA 步骤或 PROC APPEND 连接一样，结果由垂直组合的行组成。换句话说，两个查询（A 和 B）的外部并集表示 A 和 B 中的所有行，且没有重叠。如图 7.3 所示，外部并集表示整个阴影区域（A 和 B）。

## 图 7.3：两个查询的外部并集

![](img/35fc29006f7296688c128c185681e324_298_0.png)

下一个示例连接两个查询的结果。如结果所示，两个查询的行被连接。

## SQL 代码

```
PROC SQL;
SELECT prodnum, prodname, prodtype, prodcost
FROM PRODUCTS
OUTER UNION
SELECT prodnum, prodname, prodtype, prodcost
FROM PRODUCTS;
QUIT;
```

- OUTER UNION 运算符连接两个查询的结果。

## 结果

| 产品编号 | 产品名称 | 产品类型 | 产品成本 | 产品编号 | 产品名称 | 产品类型 | 产品成本 |
|---|---|---|---|---|---|---|---|
| 1110 | Dream Machine | 工作站 | $3,200.00 | . | . | . | . |
| 1200 | Business Machine | 工作站 | $3,300.00 | . | . | . | . |
| 1790 | Travel Laptop | 笔记本电脑 | $3,400.00 | . | . | . | . |
| 2101 | Analog Cell Phone | 电话 | $35.00 | . | . | . | . |
| 2102 | Digital Cell Phone | 电话 | $175.00 | . | . | . | . |
| 2200 | Office Phone | 电话 | $130.00 | . | . | . | . |
| 5001 | Spreadsheet Software | 软件 | $299.00 | . | . | . | . |
| 5002 | Database Software | 软件 | $399.00 | . | . | . | . |
| 5003 | Wordprocessor Software | 软件 | $299.00 | . | . | . | . |
| 5004 | Graphics Software | 软件 | $299.00 | . | . | . | . |
| . | . | . | . | 1110 | Dream Machine | 工作站 | $3,200.00 |
| . | . | . | . | 1200 | Business Machine | 工作站 | $3,300.00 |
| . | . | . | . | 1700 | Travel Laptop | 笔记本电脑 | $3,400.00 |
| . | . | . | . | 2101 | Analog Cell Phone | 电话 | $35.00 |
| . | . | . | . | 2102 | Digital Cell Phone | 电话 | $175.00 |
| . | . | . | . | 2200 | Office Phone | 电话 | $130.00 |
| . | . | . | . | 5001 | Spreadsheet Software | 软件 | $299.00 |
| . | . | . | . | 5002 | Database Software | 软件 | $399.00 |
| . | . | . | . | 5003 | Wordprocessor Software | 软件 | $299.00 |
| . | . | . | . | 5004 | Graphics Software | 软件 | $299.00 |

OUTER UNION 运算符自动连接两个查询的行且无重叠，除非将 CORRESPONDING（CORR）关键字指定为运算符的一部分。分配给结果的列名源自第一个查询中的名称。在下一个示例中，CORR 关键字启用具有相同名称和属性的列进行覆盖。

## SQL 代码

```
PROC SQL;
SELECT prodnum, prodname, prodtype, prodcost
FROM PRODUCTS
OUTER UNION CORR ①
SELECT prodnum, prodname, prodtype, prodcost
FROM PRODUCTS;
QUIT;
```

带有 CORR 关键字的 OUTER UNION 运算符连接并覆盖两个查询的结果。

## 结果

| 产品编号 | 产品名称 | 产品类型 | 产品成本 |
|---|---|---|---|
| 1110 | Dream Machine | 工作站 | $3,200.00 |
| 1200 | Business Machine | 工作站 | $3,300.00 |
| 1700 | Travel Laptop | 笔记本电脑 | $3,400.00 |
| 2101 | Analog Cell Phone | 电话 | $35.00 |
| 2102 | Digital Cell Phone | 电话 | $175.00 |
| 2200 | Office Phone | 电话 | $130.00 |
| 5001 | Spreadsheet Software | 软件 | $299.00 |
| 5002 | Database Software | 软件 | $399.00 |
| 5003 | Wordprocessor Software | 软件 | $299.00 |
| 5004 | Graphics Software | 软件 | $299.00 |
| 1110 | Dream Machine | 工作站 | $3,200.00 |
| 1200 | Business Machine | 工作站 | $3,300.00 |
| 1700 | Travel Laptop | 笔记本电脑 | $3,400.00 |
| 2101 | Analog Cell Phone | 电话 | $35.00 |
| 2102 | Digital Cell Phone | 电话 | $175.00 |
| 2200 | Office Phone | 电话 | $130.00 |
| 5001 | Spreadsheet Software | 软件 | $299.00 |
| 5002 | Database Software | 软件 | $399.00 |
| 5003 | Wordprocessor Software | 软件 | $299.00 |
| 5004 | Graphics Software | 软件 | $299.00 |

## 比较两个查询的行

EXCEPT 运算符比较两个查询的行，以确定对第一个表所做的更改且不存在于第二个表中。以下结果显示第一个表中不在第二个表中的新行和更改行，但不显示从第二个表中删除的行。如图 7.4 所示，指定 EXCEPT 运算符的结果表示阴影区域（A）。

## 图 7.4：比较两个表以确定添加和更改

![](img/35fc29006f7296688c128c185681e324_301_0.png)

使用包含类似信息的两个表时，可以使用 EXCEPT 运算符确定新行和修改行。EXCEPT 运算符用于识别第一个表（或查询）中的行，但不用于识别第二个表（或查询）中的行。它还唯一标识从第一个表更改到第二个表的行。列按其在 SELECT 语句中出现的顺序进行比较。

如果在 SELECT 语句中指定了通配符 "*"，则假设表在结构上彼此相同。让我们看一个示例。

假设您有 CUSTOMERS 文件的主表和备份表，并希望比较它们以识别新行和更改行。如下一个示例所示，EXCEPT 运算符返回 CUSTOMERS 表中所有不在 CUSTOMERS_BACKUP 表中的新行或更改行。如结果所示，三个新客户行被添加到 CUSTOMERS 表中，这些行之前不存在于 CUSTOMERS_BACKUP 表中。

## SQL 代码

```
PROC SQL;
    SELECT *
    FROM CUSTOMERS_BACKUP
    EXCEPT ①
    SELECT *
    FROM CUSTOMERS;
QUIT;
```

① EXCEPT 运算符比较两个表中的行，以识别存在于第一个表但不存在于第二个表中的行。

## 结果

| 客户编号 | 客户名称 | 客户所在城市 |
|---|---|---|
| 1302 | Software Intelligence Cor | Spring Valley |
| 1901 | Shipp Consulting | San Pedro |
| 1902 | Gupta Programming | Simi Valley |

## 复杂查询应用

查询应用形式多样，通常可分为三个不同的类别：

- 面向生产的查询很少更改，按需运行（例如，每日、每周、每月等），并由 SQL 语句、参数列表和/或操作查询组成。
- 临时查询通常按需构建，并且常用一次或以某种不可预测的方式来解决特定需求或问题。
- 自定义查询被归类为介于面向生产的查询和临时查询之间，即查询每次运行时基本相同，但存在条件、参数、操作处理（例如，创建新表、更新表中一个或多个行、删除表中一个或多个行、以及将一个或多个行追加到现有表）和数据差异，必须予以处理。

在本节中，介绍了一些复杂查询应用，以展示如何使用 SQL 过程来满足特定的处理和/或数据管理要求。这些应用部分是根据许多 SAS 用户的需求选择的；即模拟流行的 DATA 步骤技术作为 SQL 查询，并分享有趣的 SQL 过程编码技术和方法。

## 一对一、一对多、多对一和多对多关系

输入表通常按一个表中的行与另一个表中一个或多个行的关系方式来描述。此过程（称为两个或多个表之间的数据关系）包含四个类别：

- 一对一
- 一对多

