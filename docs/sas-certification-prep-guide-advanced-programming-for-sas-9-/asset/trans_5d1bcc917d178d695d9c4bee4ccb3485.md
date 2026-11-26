

在查看针对这些技术的对比示例之前，回顾一下有关这些做法的以下信息可能会有所帮助。

## 使用单个 DATA 步创建多个输出数据集

良好的编程做法是充分利用 DATA 步同时创建多个输出数据集的功能。与使用一系列单独的 DATA 步相比，这种方式可能更高效。使用单个 DATA 步可以节省资源，因为输入数据只读取一次。

## 对比示例：创建 SAS 数据集的多个子集

### 概述

假设您要从数据集 Retail.Customer 中创建五个数据子集。您需要为五个国家中的每个国家创建一个子集。创建多个子集的技术包括编写

- 多个 DATA 步
- 单个 DATA 步。

以下示例程序展示了每种技术。您可以将这些示例用作在您自己的环境中创建基准程序的模型。您的结果可能会因数据结构、操作环境以及站点可用资源而有所不同。您还可以查看有关消除不必要的数据遍历的一般建议。

### 编程技术

### 多个 DATA 步

此程序包含多个 DATA 步，随后从同一 Retail.Customer 数据集中读取数据五次。五个单独的 DATA 步中分别出现单独的子集 IF 语句。

```
data retail.UnitedStates;
  set retail.customer;
  if country='US';
run;
```

```
data retail.France;
  set retail.customer;
  if country='FR';
run;
```

```
data retail.Italy;
  set retail.customer;
  if country='IT';
run;
```

```
data retail.Germany;
  set retail.customer;
  if country='DE';
run;
```

```
data retail.Spain;
  set retail.customer;
  if country='ES';
run;
```

### 单个 DATA 步

此程序仅使用一个 DATA 步来创建五个输出数据集。数据集 Retail.Customer 只读取一次。此外，使用 IF-THEN/ELSE 语句有条件地将数据输出到特定数据集。

```
data retail.UnitedStates
  retail.France
  retail.Italy
  retail.Germany
  retail.Spain;
set retail.customer;
if country='US' then output retail.UnitedStates;
else if country='FR' then output retail.France;
else if country='IT' then output retail.Italy;
else if country='DE' then output retail.Germany;
else if country='ES' then output retail.Spain;
run;
```

### 一般建议

- 从 SAS 数据集创建多个子集时，使用带有 IF-THEN/ELSE IF 逻辑的单个 DATA 步将数据输出到相应的数据集。

- 由于数据可以在 Windows 和 UNIX 上缓存，因此两个程序之间可能没有显著的 I/O 差异。

## 将带有 WHERE 语句的 SORT 过程用于创建排序子集

良好的编程做法是充分利用 SORT 过程在同一 PROC 步中排序和创建子集的功能。与使用两个单独的步骤来完成此操作（即用于创建子集的 DATA 步，随后是用于排序的过程步）相比，这种方式更高效。

## 对比示例：创建 SAS 数据集的排序子集

### 概述

假设您要创建名为 Retail.Customer 的 SAS 数据集的排序子集。您只希望获取美国、法国、意大利、德国和西班牙的客户数据。

创建 SAS 数据集排序子集的技术包括

- DATA 步和 PROC SORT
- 带有 WHERE 语句的 PROC SORT。

以下示例程序展示了每种技术。您可以将这些示例用作在您自己的环境中创建基准程序的模型。您的结果可能会因数据结构、操作环境以及站点可用资源而有所不同。您还可以查看有关消除不必要的数据遍历的一般建议。

### 编程技术

- DATA 步和 PROC SORT

此程序包含两个步骤。第一步根据变量 Country 的值对观测值进行子集处理来创建 SAS 数据集。第二步按每个国家的值对数据进行排序。一次遍历所有数据并两次遍历子集可能会增加 I/O 和 CPU 操作。

```
data retail.CountrySubset;
   set retail.customer;
   where country in('US','FR','IT','DE','ES');
run;

proc sort data=retail.CountrySubset;
   by country;
run;
```

- 带有 WHERE 语句的 PROC SORT

在一个步骤中，此程序对数据进行排序，并仅选择满足 WHERE 语句条件的观测值。仅处理一次一个数据集可以节省 CPU 和 I/O 资源。

请注意，如果此程序未创建名为 Retail.CountrySubset 的第二个数据集，它将仅用部分数据覆盖名为 Retail.Customer 的数据集。

```
proc sort data=retail.customer out=retail.CountrySubset;
   by country;
   where country in('US','FR','IT','DE','ES');
run;
```

### 一般建议

- 当需要使用过程处理数据子集时，请在过程中使用 WHERE 语句，而不是创建数据子集并使用过程读取该数据。

- 编写一个既排序又创建子集的程序步骤。与编写分别用于创建子集和排序的独立程序步骤相比，这种方法可以节省程序员时间和调试时间。

## 使用 DATASETS 过程修改变量属性

使用 PROC DATASETS 而不是 DATA 步来修改数据属性。DATASETS 过程使用的资源比 DATA 步少，因为它仅处理数据集的描述符部分，而不处理数据部分。PROC DATASETS 保留排序标志以及索引。

> 注意：您不能使用 DATASETS 过程修改变量的类型、长度或位置，因为这些属性直接影响数据集的数据部分。要执行这些操作，请使用 DATA 步。

## 对比示例：更改 SAS 数据集的变量属性

### 概述

假设您要更改 Retail.NewCustomer 中的变量属性，使其与 Retail.Customer 数据集中的属性保持一致。数据集 Retail.NewCustomer 包含 89954 个观测值和 12 个变量。

以下表格显示了每个 SAS 数据集中的变量名称和格式。

| SAS 数据集 | 变量名称 | 变量格式 |
| :--- | :--- | :--- |
| Retail.Customer | Country, Birth_Date | $COUNTRY., DATE9. |
| Retail.NewCustomer | Country_ID, Birth_Date | $COUNTRY., MMDDYYP10 |

更改 SAS 数据集变量属性的技术包括

- DATA 步
- PROC DATASETS。

以下示例程序展示了每种技术。您可以将这些示例用作在您自己的环境中创建基准程序的模型。您的结果可能会因数据结构、操作环境以及站点可用资源而有所不同。您还可以查看有关消除不必要的数据遍历的一般建议。

### 编程技术

### DATA 步

此程序使用带有 RENAME 语句和 FORMAT 语句的 DATA 步来修改变量 Country_ID 和 Birth_Date 的属性。

```
data retail.newcustomer;
   set retail.newcustomer;
   rename Country_ID=country;
   format birth_date date9.;
run;
```

### PROC DATASETS

此程序使用 PROC DATASETS 修改变量 Country_ID 和 Birth_Date 的名称和格式。

```
proc datasets lib=birth.nolist;
   modify newcustomer;
   rename Country_ID=country;
   format birth_date date9.;
quit;
```

### 一般建议

- 为节省大量资源，请使用带有 NOLIST 选项的 DATASETS 过程，而不是 DATA 步，来更改 SAS 数据集的属性。

## 仅读取和写入必要数据

### 概述

最佳实践规定，您应编写仅读取和写入必要数据的程序。如果处理的观测值和变量更少，则可以节省资源。本主题介绍了许多不同的技术，这些技术可以在以下情况下提高性能：

- 从 SAS 数据集中选择观测值

- 从外部文件中选择观测值

- 在创建或报告 SAS 数据集时保留或删除变量。查看两个有用语句在选择观测值以创建子集方面的差异。

### 使用子集 IF 与 WHERE 语句选择观测值

您可以使用 WHERE 语句或子集 IF 语句来创建子集。虽然这两个语句都测试条件以确定 SAS 是否应处理观测值，但 WHERE 语句更高效。

以下图形说明了这些语句处理数据的差异。

