

- 使用单个尾随 @ 符号保留输入缓冲区，以便在变量满足 IF 条件时继续读取记录。
- 重置指针，以便可以从第一个位置开始读取记录，但使用 @1 Customer_ID。

除了对观测值进行子集化之外，还可以通过使用能够高效读取和仅写入必要数据的语句或选项来对变量进行子集化。在查看两个说明如何最佳限制读取和处理哪些变量的对比示例之前，请先了解这些有用语句和选项的工作原理。

## 使用 KEEP= 和 DROP= 语句及选项对变量进行子集化

要对变量进行子集化，可以使用

- DROP 和 KEEP 语句
- DROP= 和 KEEP= 数据集选项。

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_807_0.png)

注意：不能在同一步中同时使用 DROP 和 KEEP 语句以及 DROP= 和 KEEP= 输出数据集选项。

KEEP= 数据集选项和 DROP= 数据集选项的使用会影响资源占用，具体取决于它们是在 SET 或 MERGE 语句中使用，还是在 DATA 语句中使用。

下图显示了这些语句中的选项如何处理数据。

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_808_0.png)

在 SET 或 MERGE 语句中使用时，KEEP= 和 DROP= 数据集选项会影响哪些变量被读入程序数据向量。在 DATA 步中仅读取需要处理的变量有时可以提高效率。

在 DATA 语句中使用时，这些相同选项会在要排除的变量上设置删除标志，并影响哪些变量被写入输出数据集。

DROP 和 KEEP 语句的工作方式与 DATA 语句中的 KEEP= 或 DROP= 选项完全相同。

下表描述了 KEEP 语句和 KEEP= 数据集选项在将变量写入 SAS 数据集方面的差异。

| KEEP 语句 | KEEP= 输出数据集选项 | KEEP= 输入数据集选项 |
| :--- | :--- | :--- |
| 导致 DATA 步仅将 KEEP 语句中列出的变量写入一个或多个数据集。 | 导致 DATA 步仅将 KEEP= 变量列表中列出的变量写入输出数据集。 | 如果没有 KEEP/DROP= 输出数据集选项，则导致 DATA 步仅将 KEEP= 变量列表中列出的变量写入数据集。 |
| 如果没有 KEEP/DROP= 输入数据集选项，则使 DATA 步能够处理所有变量。 | 如果没有 KEEP/DROP= 输入数据集选项，则使 DATA 步能够处理所有变量。 | 仅允许处理 KEEP= 变量列表中列出的变量。 |
| 适用于同一 DATA 步中创建的所有数据集。 | 可以将不同变量写入不同数据集。 | 如果没有 KEEP/DROP= 输出数据集选项或 KEEP/DROP 语句，则仅允许处理 KEEP= 变量列表中列出的变量。 |
| 仅在 DATA 步中可用。 | 在 DATA 步或 PROC 步中可用。 | 在 DATA 步或 PROC 步中可用。 |

下表描述了 DROP 语句和 DROP= 数据集选项在将变量写入 SAS 数据集方面的差异。

| DROP 语句 | DROP= 输出数据集选项 | DROP= 输入数据集选项 |
|---|---|---|
| 导致 DATA 步仅将未在 DROP 语句中列出的变量写入一个或多个数据集。 | 导致 DATA 步仅将未在 DROP= 变量列表中列出的变量写入输出数据集。 | 如果没有 KEEP=/DROP= 输出数据集选项，则仅允许处理未在 DROP= 变量列表中列出的变量。 |
| 如果没有 KEEP=/DROP= 输入数据集选项，则使 DATA 步能够处理所有变量。 | 如果没有 KEEP=/DROP= 输入数据集选项，则使 DATA 步能够处理所有变量。 | 仅允许处理未在 DROP= 变量列表中列出的变量。 |
| 适用于同一 DATA 步中创建的所有数据集。 | 可以将不同变量写入不同数据集。 | 如果没有 KEEP=/DROP= 输出数据集选项或 KEEP=/DROP 语句，则仅允许处理未在 DROP= 变量列表中列出的变量。 |
| 仅在 DATA 步中可用。 | 在 DATA 步或 PROC 步中可用。 | 在 DATA 步或 PROC 步中可用。 |

## 对比示例：创建包含平均值和中位数统计量的报告

### 概述

假设您要创建一个报告，该报告包含变量 Profit 的平均值和中位数，数据来自数据集 Retail.Order_fact。

根据被消除的变量数量，在 SET 语句中使用 KEEP= 选项来限制读取哪些变量可能更高效。

读取和写入数据集变量的技术包括

- 1. 不使用 KEEP= 语句
- 2. DATA 语句中的 KEEP=
- 3. DATA 和 SET 语句中的 KEEP=
- 4. SET 和 MEANS 语句中的 KEEP=。

以下示例程序展示了每种技术。您可以将这些示例用作在您自己的环境中创建基准程序的模型。您的结果可能会因数据结构、操作环境以及站点可用资源而有所不同。您还可以查阅有关仅读取和写入必要数据的一般建议。

### 编程技术

### 不使用 KEEP= 语句

此程序从数据集 Retail.Order_fact 读取所有变量，并不限制写入输出数据集 Retail.Profit 的变量。PROC MEANS 从数据集读取所有变量。

```
data retail.profit;
 set retail.order_fact;
 if discount=. then
  Profit=(total_retail_price-costprice_per_unit)*quantity;
 else Profit=((total_retail_price*discount)-costprice_per_unit)*quantity;
 run;
 proc means data=retail.profit mean median maxdec=2;
 title 'Order Information';
 class employee_id;
 var profit;
 run;
```

### DATA 语句中的 KEEP=

此程序在 DATA 语句中使用 KEEP= 数据集选项，将两个变量写入输出数据集 Retail.Profit。PROC MEANS 仅从数据集读取两个变量。

```
data retail.profit(keep=employee_id profit);
 set retail.order_fact;
 if discount=. then
  Profit=(total_retail_price-costprice_per_unit)*quantity;
 else Profit=((total_retail_price*discount)-costprice_per_unit)*quantity;
 run;
 proc means data=retail.profit mean median maxdec=2;
 title 'Order Information';
 class employee_id;
 var profit;
 run;
```

### DATA 和 SET 语句中的 KEEP=

此程序在 SET 语句中使用 KEEP= 选项从 Retail.Order_fact 读取六个变量，并在 DATA 语句中使用 KEEP= 数据集选项将两个变量写入输出数据集 Retail.Profit。PROC MEANS 仅从数据集读取两个变量。

```
data retail.profit(keep=employee_id profit);
 set retail.order_fact(keep=employee_id total_retail_price discount
 costprice_per_unit quantity);
 if discount=. then
  Profit=(total_retail_price-costprice_per_unit)*quantity;
 else Profit=((total_retail_price*discount)-costprice_per_unit)*quantity;
 run;
 proc means data=retail.profit mean median maxdec=2;
 title 'Order Information';
 class employee_id;
 var profit;
 run;
```

### SET 和 MEANS 语句中的 KEEP=

此程序在 SET 语句中使用 KEEP= 选项从 Retail.Order_fact 读取选定变量，并在 MEANS 语句中使用 KEEP= 数据集选项仅处理统计报告所需的变量。如果您需要在 Retail.Profit 中包含更多变量以供后续处理，但仅需要两个变量供 PROC MEANS 处理，则可以执行此操作。

```
data retail.profit;
   set retail.order_fact(keep=employee_id total_retail_price discount
                    costprice_per_unit quantity);
   if discount=. then
      Profit=(total_retail_price-costprice_per_unit)*quantity;
   else Profit=((total_retail_price*discount)-costprice_per_unit)*quantity;
   run;
   proc means data=retail.profit(keep=employee_id profit) mean median maxdec=2;
      title 'Order Information';
      class employee_id;
      var profit;
   run;
```

## 一般建议

- 为减少 CPU 时间和 I/O 操作，请避免读取和写入不需要的变量。

## 对比示例：创建仅包含特定变量的 SAS 数据集

### 概述

假设您要从由 fileref Rawdata 引用的外部文件读取数据，并创建仅包含变量 Customer_ID、Country、Gender 和 Customer_Name 的 SAS 数据集。

完成此任务的技术包括

- 1. 读取所有字段
- 2. 读取选定字段。

以下示例程序展示了每种技术。您可以将这些示例用作在您自己的环境中创建基准程序的模型。您的结果可能会因数据结构、操作环境以及站点可用资源而有所不同。您还可以查阅有关仅读取和写入必要数据的一般建议。

