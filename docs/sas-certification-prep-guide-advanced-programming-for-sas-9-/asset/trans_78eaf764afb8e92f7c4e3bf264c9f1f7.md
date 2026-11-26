

## Query 1: 从大型数据集中提取小子集

您想要生成的第一个报告显示 Company.Orders_large 中在 1998 年 1 月 10 日下的所有订单。您的查询如下所示，以及您估计的子集大小：

| Query | Subset Size |
| :--- | :--- |
| data _null_; set company.orders_large; where order_date='10JAN1998'd; run; | 2232 个观测值（共 19,033,380 个）= 数据集的 < 0.02% |

因为子集小于整个数据集的 3%，所以在 Order_Date 上使用索引应比使用顺序访问更高效。如果可用索引，SAS 将使用索引进行 WHERE 处理。为提高性能，您应在运行此程序之前在 Order_Date 上创建索引。

## Query 2: 从大型数据集中提取大子集

第二个报告显示 Company.Orders_large 中在 2000 年 1 月 1 日之前下的所有订单。您的查询和估计的子集大小如下所示：

| Query | Subset Size |
| :--- | :--- |
| data _null_; set company.orders_large; where order_date<'01JAN2000'd; run; | 12,752,365 个观测值（共 19,033,380 个）= 约占数据集的 67% |

因为子集超过整个数据集的 33%，所以使用索引可能不如使用顺序访问高效。SAS 可能不会对 WHERE 处理使用索引。

## Query 3: 从小型数据集中提取小子集

第三个报告显示较小数据集 Company.Orders_small 中在 1998 年 6 月 30 日下的所有订单。您的查询和估计的子集大小如下所示：

| Query | Subset Size |
| :--- | :--- |
| data _null_; set company.orders_small; where order_date='30JUN1998'd; run; | 2 个观测值（共 140 个）= 数据集的 < 2% |

因为子集小于整个数据集的 3%，所以 SAS 将对 WHERE 处理使用索引。但是，数据文件的页数少于三页，因此使用顺序访问更高效。在这种情况下，最好不要创建索引。

## 使用 IDXWHERE= 和 IDXNAME= 选项控制索引使用

### 用法

在大多数情况下，最好让 SAS 自行决定是否对 WHERE 处理使用索引。但是，有时您可能希望控制 SAS 是否使用现有索引。例如，如果您知道查询将选择一个大子集，因此索引访问将不高效，您可以指示 SAS 忽略任何索引，并通过对数据集进行顺序搜索来满足 WHERE 表达式的条件。或者，如果查询将选择一个小子集且有多个可用索引，您可以确保 SAS 使用特定索引来处理 WHERE 语句。最后，在进行基准测试时，您可能希望强制 SAS 使用（或不使用）索引。

您应熟悉数据集选项 IDXWHERE= 和 IDXNAME=，您可以使用它们来控制索引使用：

| Option | Action |
| :--- | :--- |
| IDXWHERE= | 指定 SAS 是否应使用索引来处理 WHERE 表达式，无论 SAS 估计哪种访问方法更快。您不能使用 IDXWHERE= 来覆盖处理 BY 语句时的索引使用。 |
| IDXNAME= | 导致 SAS 使用特定索引。 |

> **注意：** 您可以使用 IDXWHERE= 或 IDXNAME=，但不能同时使用两者来控制索引使用。

有关 IDXWHERE= 和 IDXNAME= 数据集选项的更多信息，请参见第 238 页的“使用 PROC SQL 创建和管理索引”。

### 指定 MSGLEVEL=I 以确定 SAS 是否正在使用索引

要确定 SAS 是否正在使用索引来处理 WHERE 表达式，您可以将 I 指定为 MSGLEVEL= 系统选项的值。使用 MSGLEVEL=I 会导致 SAS 在 SAS 日志中显示有关索引使用的信息。

> **注意：** 为了充分利用资源，仅在调试和验证索引使用时才使用 MSGLEVEL=I。

> **注意：** 有关 MSGLEVEL= 系统选项的更多信息，请参见第 470 页的“创建样本和索引”或第 238 页的“使用 PROC SQL 创建和管理索引”。

### 示例：使用 IDXWHERE=NO 阻止索引使用

假设您编写了以下查询，该查询列出公司销售部门的所有员工：

```
proc print data=company.organization;
   where department='Sales';
run;
```

现在假设在数据集 Company.Organization 的变量 Department 上定义了一个索引。您知道 Department 在 65% 的观测值中具有 Sales 值，因此 SAS 对 WHERE 处理使用索引并不高效。为确保 SAS 不使用索引，请在数据集名称后指定 IDXWHERE=NO。在程序开头，您还可以添加一个指定 MSGLEVEL=I 的 OPTIONS 语句，以在 SAS 日志中显示有关索引使用的消息。修改后的程序如下所示：

```
options msglevel=I;
proc print data=company.organization (idxwhere=no);
   where department='Sales';
run;
```

运行此程序时，SAS 日志指示未对处理使用索引。

| INFO: 数据集选项 (IDXWHERE=NO) 强制对数据进行顺序遍历，而不是对 where 子句处理使用索引。 |
|---|

## 比较生成详细报告的过程

### 概述

当您想要使用查询生成详细报告时，可以在 PRINT 过程和 SQL 过程之间进行选择：

| Procedure | Description |
|---|---|
| PROC PRINT | 快速生成数据列表<br>可提供标题、脚注和列合计 |
| PROC SQL | 结合 SQL 和 SAS 功能（如格式）<br>可在创建报告的同一步骤中操作数据并创建 SAS 数据集<br>可生成列和行统计信息<br>对输出的控制不如 PROC PRINT 多 |

要执行特定任务，像 PROC PRINT 这样单一用途的工具通常比像 PROC SQL 这样多用途的工具使用更少的计算机资源。但是，PROC SQL 通常需要更少且更短的语句来实现您想要的结果。

为了说明 PROC PRINT 和 PROC SQL 之间资源使用的差异，请考虑一些示例查询。

### 示例：使用 PROC PRINT 和 PROC SQL 创建详细报告

假设您正在使用数据集 Company.Products，并且想要生成四种类型的详细报告：

- 简单详细报告
- 子集详细报告
- 排序详细报告
- 排序子集详细报告。

对于前三个报告，PROC PRINT 程序可能比 PROC SQL 程序使用更少的资源。对于最后一个报告，两个程序的资源使用可能大致相同。

### 报告 1：简单详细报告

简单详细报告列出所有产品的产品 ID、产品名称和供应商名称。生成此报告的 PROC PRINT 程序和 PROC SQL 程序如下所示：

| PROC PRINT | PROC SQL |
|---|---|
| proc print data=company.products;<br>var product_id product_name<br>supplier_name;<br>run; | proc sql;<br>select product_id product_name<br>supplier_name<br>from company.products;<br>quit; |

在这种情况下，PROC PRINT 程序可能比 PROC SQL 程序使用更少的 CPU 和内存资源。I/O 资源使用应该大致相同。

### 报告 2：子集详细报告

子集详细报告列出来自瑞典 (SE) 的所有产品的产品 ID、产品名称和供应商名称。生成此报告的 PROC PRINT 程序和 PROC SQL 程序如下所示：

| PROC PRINT | PROC SQL |
|---|---|
| proc print data=company.products;<br>var product_id product_name<br>supplier_name;<br>where supplier_country='SE';<br>run; | proc sql;<br>select product_id product_name<br>supplier_name<br>from company.products<br>where supplier_country='SE';<br>quit; |

两个步骤都使用 WHERE 处理来对数据进行子集化。在这种情况下，PROC PRINT 程序可能比 PROC SQL 程序使用更少的 CPU 和内存资源。I/O 资源使用应该大致相同。

