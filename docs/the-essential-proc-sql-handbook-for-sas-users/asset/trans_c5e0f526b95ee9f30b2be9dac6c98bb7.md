

## 艺术、工程及医学类图书订单

数量 > 100 且总销售额 > $1000  
2004 年 1 月 1 日至 2004 年 6 月 30 日

| 书名 | 客户 | 总销售额 | 数量 |
| :--- | :--- | :--- | :--- |
| 水资源管理 | Heffers Booksellers | $225,000.00 | 5,000 |
| 藏医学 | 芝加哥州立大学 | $41,820.00 | 1,230 |
| 空间科学 | 芝加哥州立大学 | $39,375.00 | 700 |
| 学校教育中的医学教育 | 劳伦斯书店 | $15,312.50 | 350 |

![](img/7f8c1489153dfbbd285318e55a852e80_142_0.png)

# 第 4 章

## 函数

- SAS 函数和 PROC SQL 131
  - 在 SAS 版本 8 和 9 中引入的 SAS 函数 133
  - PROC SQL 函数名称 134
  - 作为单行函数和汇总函数运行的 SAS 函数 134
  - 在 PROC SQL 中不可用的 SAS 函数 134
  - 仅在 PROC SQL 中可用的函数 135
- 单行函数 135
  - 单行函数参数 140
  - 特殊单行函数 148
- 汇总函数 150
  - 汇总函数参数 154
  - 重新合并汇总函数结果 156

## SAS 函数与 PROC SQL

PROC SQL 支持几乎所有 SAS DATA 步函数，这使得 SAS SQL 语言相比其他特定于数据库的 SQL 产品具有明显的优势。关于每个函数的详细说明都包含在 *SAS Language Reference: Dictionary*（SAS 语言参考：字典）中。

PROC SQL 函数根据它们操作的行数分为两大类。第一类涵盖单行函数，它们为表中的每一行返回一个值。第二类涵盖汇总函数，它们为表中的若干行返回一个值。此外，还有几类可在 PROC SQL 中使用的 SAS 函数。下表总结了它们的使用情况。

| 函数类别 | 单行函数 | 汇总函数 | 不可用 |
|---|---|---|---|
| 算术 | √ | MAX, MIN | |
| 数组 | | | √ |
| 字符 | √ | | |
| 日期和时间 | √ | | |
| 财务 | √ | | |
| 数学 | √ | | |
| 概率 | √ | | |
| 分位数 | √ | | |
| 随机数 | √ | | |
| 样本统计 | KURTOSIS, SKEWNESS | 除单行函数部分提到的那些以外的所有函数 * | |
| 特殊函数 | SYMGET, INPUT, PUT, SOUNDEX | | DIF, LAG |
| 仅限 PROC SQL | COALESCE | | |

* SUMWGT 限制为每行权重为 1

**SAS/ACCESS 和 SQL 直通功能用户：** 传递给关系数据库管理系统（RDBMS）进行处理的 PROC SQL 查询的内部 SELECT 语句可以包含在该数据库的 SQL 语言中有效的任何函数。例如，使用 SQL 直通功能配合 Oracle 时，DECODE 和 NVL 是可用的。

本章讨论的一些函数不能包含在 PROC SQL 查询的内部 SELECT 语句中，因为它们在许多特定于数据库的 SQL 语言中是未知的。

不过，通过自 SAS 版本 8 起可用的 LIBNAME 语句引用存储在数据库中的表时，可以使用这些函数。在这种情况下，SAS 特有的函数会在 SAS 会话内进行处理。

## 在 SAS 版本 8 和 9 中引入的 SAS 函数

在 SAS 版本 8 和 9 中，已添加了多个新函数，并对现有函数进行了修改。每个函数的完整说明都可以在 *SAS Language Reference: Dictionary* 中获取。以下表格简要总结了 SQL 语句中常用的一些新增和修改后的函数。

| 函数名称 | 新增/修改（版本） | 描述 |
|---|---|---|
| BTRIM | 新增 (8.2) | 删除字符串开头、结尾或两端的单个字符。 |
| FOLD | 新增 (8.2) | 更改参数的大小写。 |
| PUT | 修改 | 现在允许对带有格式的值进行对齐。 |
| SCAN | 修改 | 表达式现在可以从右向左以及从左向右进行扫描。 |
| SUBSTRN | 新增 (9.0) | 提供与 SUBSTR 函数相同的功能；但是，它允许结果长度为零。SUBSTR 函数仍可使用。 |

**SAS/ACCESS 和 SQL 直通功能用户：** 使用 SAS/ACCESS LIBNAME 语句时，可以自动将某些 SAS 函数转换为特定于数据库的函数。因此，这些函数的处理将由 RDBMS 处理，性能可能会有所显著提升。SQL 直通功能的内部 SELECT 语句必须使用 RDBMS 支持的函数。请参考 RDBMS 文档了解您的数据库系统中可用的函数。

可以在 PROC SQL 语句中设置选项 SASTTRACE 和 SASTRACELOC 以获取提交给数据库的语句的详细信息。如果为 SASTRACELOC 设置了 SASLOG，则信息将写入 SAS 日志。或者，可以指定目录路径和文件名，以便将跟踪信息重定向到外部文件。

```sas
PROC SQL;
OPTIONS SASTTRACE='...D' SASTRACELOC=SASLOG;
```

## PROC SQL 函数名称

当在 PROC SQL 中使用时，有多个 SAS DATA 步函数可以通过其他名称引用。某些函数的 ANSI SQL 命名标准与 SAS DATA 步函数不同。因此，某些函数在 SQL 查询中可以通过 SAS DATA 步函数名称或 ANSI SQL 标准进行引用。

下表提供了受影响函数的 SAS DATA 步和 ANSI SQL 标准名称。

| 函数名称 | | 在 PROC SQL 中的使用 | 函数描述 |
|---|---|---|---|
| SAS DATA 步 | ANSI SQL | | |
| MEAN | AVG | MEAN, AVG | 算术平均值 |
| N, FREQ | COUNT | N, COUNT, FREQ | 非缺失值的数量 |

## 作为单行函数和汇总函数运行的 SAS 函数

汇总函数可以作为单行函数或汇总函数运行。这些包括大多数样本统计函数，如 MAX、MIN 和 MEAN。

如果这些函数的参数由两个或更多列组成，它们将作为单行函数运行。使用每行中的列值来生成该行的结果。

如果将单个列作为函数的参数提供，则该函数作为汇总函数运行。使用组中每个所选行中该列的值来生成一个结果。

## 在 PROC SQL 中不可用的 SAS 函数

有多个 SAS DATA 步函数对 PROC SQL 用户不可用。PROC SQL 不像 SAS DATA 步那样处理记录。因此，无法引用由 SELECT 语句检索的上一条记录或第 n 条之前的记录。因此，DIF 和 LAG 函数无法在 PROC SQL 中实现。

PROC SQL 对数组处理的 handling 方式也与 SAS DATA 步不同。因此，DIM、HBOUND 和 LBOUND 数组函数在 SQL 查询中不可用。

在 DATA 步处理期间返回宏变量值的 SYMGET 函数不能添加到 SQL 语句中。该函数有 PROC SQL 替代方案，将在第 7 章“构建交互式应用程序”中详细讨论。

## 仅在 PROC SQL 中可用的函数

COALESCE 函数是 ANSI SQL 函数，在 SAS 语言中不可用，但可与 PROC SQL 一起使用。它是一个单行函数，报告在每行中包含在其参数列表中的列中遇到的第一个非缺失值。关于此函数的更多信息将在本章的下一节中提供。

## 单行函数

单行函数是指从函数参数计算出的每行返回一个值的函数。当函数用于 SELECT 语句中时，它基本上会导致创建一个新的变量。如果没有应用别名或标签，报表将不会提供标题。此外，虽然将完整函数包含在 WHERE 子句中作为行选择标准的条件部分，但这可能会变得繁琐。

**提示：** 单行函数参数可以是表列、表达式或其他函数。

以下示例展示了一个简单的单行函数，它包含在 SELECT 和 WHERE 子句中。SELECT 子句中的函数没有应用别名或标题。因此，必须在 WHERE 子句中输入完整函数，并且报表中不会为新值包含列标题。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT title, round(stock*price)
FROM bluesky.stock
WHERE round(stock*price) < 3000;
```

