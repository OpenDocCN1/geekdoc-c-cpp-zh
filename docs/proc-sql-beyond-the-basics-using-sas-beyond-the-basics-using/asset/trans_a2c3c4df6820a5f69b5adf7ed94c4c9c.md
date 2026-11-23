

WHEN 'Laptop' THEN 'Hardware'
WHEN 'Phone' THEN 'Hardware'
WHEN 'Software' THEN 'Software'
WHEN 'Workstation' THEN 'Hardware'
ELSE 'Unknown'
END AS Product_Classification
FROM PRODUCTS;
QUIT;

### 结果

| 产品名称 | 产品分类 |
|---|---|
| Dream Machine | 硬件 |
| Business Machine | 硬件 |
| Travel Laptop | 硬件 |
| Analog Cell Phone | 硬件 |
| Digital Cell Phone | 硬件 |
| Office Phone | 硬件 |
| Spreadsheet Software | 软件 |
| Database Software | 软件 |
| Wordprocessor Software | 软件 |
| Graphics Software | 软件 |

下一个示例使用简单的 CASE 表达式对 PRODUCTS 表中的产品（例如，Laptop/Workstation、Phone 和 Software）进行分类。PUT 函数将数值定义的 PRODNUM 列转换为字符值，然后 SUBSTR 函数提取 PRODNUM 列的第一个位置，用于 WHEN-THEN 逻辑条件中的分类目的。最后，使用 AS 关键字为输出列分配列标题。

### SQL 代码

```
PROC SQL;
SELECT PRODNAME,
       PRODNUM,
       CASE SUBSTR( PUT( PRODNUM, 4. ), 1, 1)
       WHEN '1' THEN 'Laptop/Workstation'
       WHEN '2' THEN 'Phone'
       WHEN '5' THEN 'Software'
       ELSE 'Unknown'
       END AS Product_Classification
FROM PRODUCTS
ORDER BY PRODNUM;
QUIT;
```

### 结果

| 产品名称 | 产品编号 | 产品分类 |
|---|---|---|
| Dream Machine | 1110 | 笔记本电脑/工作站 |
| Business Machine | 1200 | 笔记本电脑/工作站 |
| Travel Laptop | 1700 | 笔记本电脑/工作站 |
| Analog Cell Phone | 2101 | 电话 |
| Digital Cell Phone | 2102 | 电话 |
| Office Phone | 2200 | 电话 |
| Spreadsheet Software | 5001 | 软件 |
| Database Software | 5002 | 软件 |
| Wordprocessor Software | 5003 | 软件 |
| Graphics Software | 5004 | 软件 |

下一个示例应用子查询（有关更多信息，请参见第 7 章“编写复杂查询”中的“子查询”部分），从前一个示例创建的 Product_Classification 结果中筛选出软件产品。

### SQL 代码

```
PROC SQL;
SELECT *
FROM
(SELECT PRODNAME,
PRODNUM,
CASE SUBSTR(PUT(PRODNUM,4.),1,1)
WHEN '1' THEN 'Laptop/Workstation'
WHEN '2' THEN 'Phone'
WHEN '5' THEN 'Software'
ELSE 'Unknown'
END AS Product_Classification
FROM PRODUCTS
)
WHERE Product_Classification = 'Software';
QUIT;
```

### 结果

| 产品名称 | 产品编号 | 产品分类 |
| :--- | :--- | :--- |
| Spreadsheet Software | 5001 | 软件 |
| Database Software | 5002 | 软件 |
| Wordprocessor Software | 5003 | 软件 |
| Graphics Software | 5004 | 软件 |

## WHERE 子句中的简单 CASE 表达式

在上一节中，我们考察了 SELECT 子句中简单 CASE 表达式的语法和应用。在本节中，我们将探讨 WHERE 子句中简单 CASE 表达式的语法和应用。由于 SQL 过程支持在任何可以使用表达式的地方使用 CASE 表达式，我们将学习查询可以直接将 CASE 表达式的结果值传递给 WHERE 子句，以替代硬编码值，从而受益于此功能。

### SQL 代码

```
PROC SQL;
SELECT MANUNAME,
       MANUSTAT
FROM MANUFACTURERS
WHERE CASE MANUSTAT
      WHEN 'CA' THEN 1
      ELSE 0
      END;
QUIT;
```

### 结果

SAS 系统

| 制造商名称 | 制造商所在州 |
|---|---|
| Global Comm Corp | CA |
| Storage Devices Inc | CA |
| KPL Enterprises | CA |
| San Diego PC Planet | CA |

## 使用简单 CASE 表达式创建自定义列表

可以使用简单的 CASE 表达式在 SELECT 和 ORDER BY 子句中对自定义显示和顺序进行编码。以下示例说明了一种独特的方法：通过为 PRODUCTS 表中的每个产品编写单独的 CASE 逻辑，来创建产品及其可用性列表。生成的输出显示值“1”表示它对输出列表有贡献，或显示值“0”表示它对输出列表没有贡献。

### SQL 代码

```
OPTIONS LS=120;
PROC SQL;
SELECT PRODNAME,
   PRODCOST,
   CASE PRODTYPE WHEN 'Laptop' THEN 1 ELSE 0 END
      AS LaptopRequest,
   CASE PRODTYPE WHEN 'Workstation' THEN 1 ELSE 0 END
      AS WorkstationRequest,
   CASE PRODTYPE WHEN 'Phone' THEN 1 ELSE 0 END
      AS PhoneRequest,
   CASE PRODTYPE WHEN 'Software' THEN 1 ELSE 0 END
      AS SoftwareRequest
FROM PRODUCTS
ORDER BY CASE PRODTYPE WHEN 'Laptop' THEN 1 ELSE 0 END,
   CASE PRODTYPE WHEN 'Workstation' THEN 1 ELSE 0 END,
   CASE PRODTYPE WHEN 'Phone' THEN 1 ELSE 0 END,
   CASE PRODTYPE WHEN 'Software' THEN 1 ELSE 0 END;
QUIT;
```

### 结果

| 产品名称 | 产品成本 | 笔记本电脑请求 | 工作站请求 | 电话请求 | 软件请求 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Wordprocessor Software | $299.00 | 0 | 0 | 0 | 1 |
| Graphics Software | $299.00 | 0 | 0 | 0 | 1 |
| Spreadsheet Software | $299.00 | 0 | 0 | 0 | 1 |
| Database Software | $399.00 | 0 | 0 | 0 | 1 |
| Office Phone | $130.00 | 0 | 0 | 1 | 0 |
| Digital Cell Phone | $175.00 | 0 | 0 | 1 | 0 |
| Analog Cell Phone | $35.00 | 0 | 0 | 1 | 0 |
| Dream Machine | $3,200.00 | 0 | 1 | 0 | 0 |
| Business Machine | $3,300.00 | 0 | 1 | 0 | 0 |
| Travel Laptop | $3,400.00 | 1 | 0 | 0 | 0 |

## HAVING 子句中的简单 CASE 表达式

HAVING 子句用于 SQL 查询中，以筛选 GROUP BY 子句中指定的聚合。在本示例中，SELECT 子句从 MANUFACTURERS 表返回制造商名称及其所在州。HAVING 子句中的 CASE 表达式将 SELECT 子句返回的内容限制为仅居住在加利福尼亚州的制造商。

### SQL 代码

```
PROC SQL;
   SELECT MANUNAME,
          MANUSTAT
   FROM MANUFACTURERS
   HAVING CASE MANUSTAT
         WHEN 'CA' THEN 1
         ELSE 0
         END;
QUIT;
```

### 结果

| 制造商名称 | 制造商所在州 |
|---|---|
| Global Comm Corp | CA |
| Storage Devices Inc | CA |
| KPL Enterprises | CA |
| San Diego PC Planet | CA |

在下一个示例中，SELECT 子句从 PRODUCTS 表返回最昂贵的产品，HAVING 子句中的 CASE 表达式将结果限制为成本超过 $300.00 的软件产品。

### SQL 代码

```
PROC SQL;
    SELECT PRODNAME,
           PRODTYPE,
           MAX(PRODCOST) AS Product_Cost FORMAT=DOLLAR10.2
    FROM PRODUCTS
    GROUP BY PRODTYPE
    HAVING CASE PRODTYPE
             WHEN 'Software' THEN PRODCOST
             ELSE 0
           END > 300;
QUIT;
```

### 结果

| 产品名称 | 产品类型 | 产品成本 |
|---|---|---|
| Database Software | 软件 | $3,400.00 |

## 连接构造中的简单 CASE 表达式

可以在连接构造中指定 CASE 表达式，以筛选 GROUP BY 子句中指定的聚合。在本示例中，SELECT 子句从 MANUFACTURERS 表返回制造商名称及其所在州。HAVING 子句中的 CASE 表达式将 SELECT 子句返回的内容限制为仅居住在加利福尼亚州的制造商。

### SQL 代码

```
PROC SQL;
SELECT PRODNAME,
       PRODTYPE,
       MANUNAME
FROM PRODUCTS F,
     MANUFACTURERS M
WHERE F.MANUNAME = M.MANUNUM AND
      CASE PRODTYPE
      WHEN 'Software' THEN 1
      ELSE 0
      END;

QUIT;
```

### 结果

| 产品名称 | 产品类型 | 制造商名称 |
| :--- | :--- | :--- |
| Spreadsheet Software | 软件 | KPL Enterprises |
| Database Software | 软件 | KPL Enterprises |
| Wordprocessor Software | 软件 | KPL Enterprises |
| Graphics Software | 软件 | KPL Enterprises |

## 使用简单 CASE 表达式防止除以零错误

除以零错误可能会给查询带来许多问题，包括严重的性能下降。在下一个示例中，在 SELECT 子句中指定了一个简单的 CASE 表达式，以防止除以零错误。使用 INVENTORY 表，CASE 表达式指示 SAS 忽略对包含 INVENQTY 值为零的产品执行任何计算（通过分配布尔值 false）。否则，将计算方程式 INVENCST / INVENQTY，并且 WHERE 子句会选择成本超过 $1,000.00 的产品。使用 AS 关键字为新列分配名为 Average_Cost 的列标题。

### SQL 代码

```
PROC SQL;
SELECT PRODNUM,
       INVENQTY,
       INVENCST,
       CASE INVENQTY
```

