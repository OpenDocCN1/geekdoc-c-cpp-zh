

- 与 NODUPRECS 选项一起使用
- 后跟 FIRST，在 DATA 步中处理
- 与 DUPOUT= 选项一起使用，以将删除的观察写入数据集。

通常，使用 NODUPKEY 选项的 PROC SORT 所使用的 I/O 和 CPU 时间少于后跟使用 FIRST 处理的 DATA 步的 PROC SORT。在查看比较示例之前，请先查看上面列出的每种技术。

## 使用 NODUPKEY 选项

NODUPKEY 选项用于检查并消除具有重复 BY 变量值的观察。如果指定此选项，则 PROC SORT 会将每个观察的所有 BY 变量值与之前写入输出数据集的观察的值进行比较。如果找到精确匹配，则该观察不会写入输出数据集。

### 语法形式，带有 NODUPKEY 选项的 PROC SORT：

```
PROC SORT DATA=SAS-data-set-name NODUPKEY;
```

where

SAS-data-set-name 是有效的 SAS 数据集名称。

## 示例

SAS 数据集 Company.Reorder 包含两个重复的观察。观察 9 是观察 1 的重复项，观察 7 是观察 2 的重复项。当按 Product_Line 和 Product_Name 的值对数据进行排序并使用 NODUPKEY 选项时，将删除重复的观察。

```
proc sort data=company.reorder nodupkey;
by product_line product_name;
run;
```

## 表 23.7 SAS 数据集 Company.Reorder

| 观察数 | 产品线 | 产品名称 | 供应商名称 |
|---|---|---|---|
| 1 | Children | Ski Jacket w/Removable Fleece | Scandinavian Clothing A/S |
| 2 | Children | Kids Children's Fleece Hat | 3Top Sports |
| 3 | Clothes & Shoes | Watchit 120 Sterling/Reflective | Eclipse Inc |
| 4 | Sports | Sparkle Spray Blue | CrystalClear Optics Inc |
| 5 | Outdoors | Money Purse, Black | Top Sports |
| 6 | Sports | Mayday Serious Down Jacket | Mayday Inc |
| 7 | Children | Kids Children's Fleece Hat | 3Top Sports |
| 8 | Clothes & Shoes | Typhoon Linen Pants | Typhoon Clothing |
| 9 | Children | Ski Jacket w/Removable Fleece | Scandinavian Clothing A/S |

## 表 23.8 SAS 数据集 Company.Reorder，删除重复观察之前

| 观察数 | 产品线 | 产品名称 | 供应商名称 |
|---|---|---|---|
| 1 | Children | Kids Children's Fleece Hat | 3Top Sports |
| 2 | Children | Kids Children's Fleece Hat | 3Top Sports |
| 3 | Children | Ski Jacket w/Removable Fleece | Scandinavian Clothing A/S |
| 4 | Children | Ski Jacket w/Removable Fleece | Scandinavian Clothing A/S |
| 5 | Clothes & Shoes | Typhoon Linen Pants | Typhoon Clothing |
| 6 | Clothes & Shoes | Watchit 120 Sterling/Reflective | Eclipse Inc |
| 7 | Outdoors | Money Purse, Black | Top Sports |
| 8 | Sports | Mayday Serious Down Jacket | Mayday Inc |
| 9 | Sports | Sparkle Spray Blue | CrystalClear Optics Inc |

## 表 23.9 SAS 数据集 Company.Reorder，已删除重复观察

| 观察数 | 产品线 | 产品名称 | 供应商名称 |
|---|---|---|---|
| 1 | Children | Kids Children's Fleece Hat | 3Top Sports |
| 2 | Children | Ski Jacket w/Removable Fleece | Scandinavian Clothing A/S |
| 3 | Clothes & Shoes | Typhoon Linen Pants | Typhoon Clothing |
| 4 | Clothes & Shoes | Watchit 120 Sterling/Reflective | Eclipse Inc |
| 5 | Outdoors | Money Purse, Black | Top Sports |
| 6 | Sports | Mayday Serious Down Jacket | Mayday Inc |
| 7 | Sports | Sparkle Spray Blue | CrystalClear Optics Inc |

## 使用 NODUPRECS 选项

NODUPRECS 选项用于检查并消除连续的重复观察。与 NODUPKEY 选项不同，NODUPRECS 选项会将每个观察的所有变量值与之前写入输出数据集的观察的值进行比较。如果找到精确匹配，则该观察不会写入输出数据集。

### 语法形式，带有 NODUPRECS 选项的 PROC SORT：

```
PROC SORT DATA=SAS-data-set-name NODUPRECS;
```

where

SAS-data-set-name 是有效的 SAS 数据集名称。

> 注：NODUP 是 NODUPRECS 的别名。

由于 NODUPRECS 仅检查连续观察，因此输出数据集中可能仍保留一些非连续的重复观察。可以通过对所有变量进行排序，使用此选项删除所有重复项。

## 示例

当使用 BY 变量 Product_Line 和 NODUPRECS 选项对 Company.Reorder 进行排序时，包含产品名称 Kids Children's Fleece Hat 的重复观察会被消除，因为它与之前写入输出数据集的观察完全匹配。包含产品名称 Ski Jacket w/Removable Fleece 的重复观察会被保留，因为它与之前写入输出数据集的观察不完全匹配。

```
proc sort data=company.reorder noduprecs;
by product_line;
run;
```

## 表 23.10 SAS 数据集 Company.Reorder

| 观察数 | 产品线 | 产品名称 | 供应商名称 |
|---|---|---|---|
| 1 | Children | Ski Jacket w/Removable Fleece | Scandinavian Clothing A/S |
| 2 | Children | Kids Children's Fleece Hat | 3Top Sports |
| 3 | Clothes & Shoes | Watchit 120 Sterling/Reflective | Eclipse Inc |
| 4 | Sports | Sparkle Spray Blue | CrystalClear Optics Inc |
| 5 | Outdoors | Money Purse, Black | Top Sports |
| 6 | Sports | Mayday Serious Down Jacket | Mayday Inc |
| 7 | Children | Kids Children's Fleece Hat | 3Top Sports |
| 8 | Clothes & Shoes | Typhoon Linen Pants | Typhoon Clothing |
| 9 | Children | Ski Jacket w/Removable Fleece | Scandinavian Clothing A/S |

## 表 23.11 SAS 数据集 Company.Reorder，删除重复观察之前

| 观察数 | 产品线 | 产品名称 | 供应商名称 |
|---|---|---|---|
| 1 | Children | Ski Jacket w/Removable Fleece | Scandinavian Clothing A/S |
| 2 | Children | Kids Children's Fleece Hat | 3Top Sports |
| 3 | Children | Kids Children's Fleece Hat | 3Top Sports |
| 4 | Children | Ski Jacket w/Removable Fleece | Scandinavian Clothing A/S |
| 5 | Clothes & Shoes | Watchit 120 Sterling/Reflective | Eclipse Inc |
| 6 | Clothes & Shoes | Typhoon Linen Pants | Typhoon Clothing |
| 7 | Outdoors | Money Purse, Black | Top Sports |
| 8 | Sports | Sparkle Spray Blue | CrystalClear Optics Inc |
| 9 | Sports | Mayday Serious Down Jacket | Mayday Inc |

## 表 23.12 SAS 数据集 Company.Reorder，剩余重复观察

| 观察数 | 产品线 | 产品名称 | 供应商名称 |
|---|---|---|---|
| 1 | Children | Ski Jacket w/Removable Fleece | Scandinavian Clothing A/S |
| 2 | Children | Kids Children's Fleece Hat | 3Top Sports |
| 3 | Children | Ski Jacket w/Removable Fleece | Scandinavian Clothing A/S |
| 4 | Clothes & Shoes | Watchit 120 Sterling/Reflective | Eclipse Inc |
| 5 | Clothes & Shoes | Typhoon Linen Pants | Typhoon Clothing |
| 6 | Outdoors | Money Purse, Black | Top Sports |
| 7 | Sports | Sparkle Spray Blue | CrystalClear Optics Inc |
| 8 | Sports | Mayday Serious Down Jacket | Mayday Inc |

当按 Product_Line 和 Product_Name 对 Company.Reorder 进行排序并使用 NODUPRECS 选项时，两个重复观察都会被删除。

```
proc sort data=company.reorder noduprecs;
by product_line product_name;
run;
```

## 表 23.13 SAS 数据集 Company.Reorder，已删除两个重复观察

| 观察数 | 产品线 | 产品名称 | 供应商名称 |
|---|---|---|---|
| 1 | Children | Kids Children's Fleece Hat | 3Top Sports |
| 2 | Children | Ski Jacket w/Removable Fleece | Scandinavian Clothing A/S |
| 3 | Clothes & Shoes | Typhoon Linen Pants | Typhoon Clothing |
| 4 | Clothes & Shoes | Watchit 120 Sterling/Reflective | Eclipse Inc |
| 5 | Outdoors | Money Purse, Black | Top Sports |
| 6 | Sports | Mayday Serious Down Jacket | Mayday Inc |
| 7 | Sports | Sparkle Spray Blue | CrystalClear Optics Inc |

注：SORTDUP= 系统选项控制 NODUPRECS 处理的工作方式。指定 SORTDUP=PHYSICAL 将基于数据集中的所有变量删除重复项。这是默认设置。指定 SORTDUP=LOGICAL 将仅基于在处理 DROP= 和 KEEP= 数据集选项后保留的变量删除重复项。有关更多信息，请参阅 SAS 文档。

## 使用 EQUALS | NOEQUALS 选项

EQUALS | NOEQUALS 是 SORT 过程选项，有助于确定输出数据集中观察的顺序。当使用 NODUPRECS 或 NODUPKEY 从输出数据集中删除观察时，EQUALS 或 NOEQUALS 的选择会影响删除哪些观察。

EQUALS 是默认设置。对于具有相同 BY 变量值的观察，EQUALS 会在输出数据集中保持输入数据集的顺序。NOEQUALS 不一定在输出数据集中保留此顺序。NOEQUALS 可以节省 CPU 时间和内存资源。

## 示例

以下程序使用带有 NODUPKEY 选项和 NOEQUALS 选项的 PROC SORT 创建一个输出数据集，该数据集仅包含每个 BY 组中的第一个观察。请注意，当使用 EQUALS 选项时，输出数据集 Work.New 包含不同的观察。

```
proc sort data=company.products out=work.new
   nodupkey noequals;
   by product_line;
run;

