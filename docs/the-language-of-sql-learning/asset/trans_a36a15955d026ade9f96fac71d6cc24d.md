
## 使用 ROLLUP 添加小计

在上一章中，我们展示了如何使用 `GROUP BY` 子句将数据分组。通常当数据被分组时，某些列可能会被聚合，以提供该列数值的总和。为了回顾这个场景，让我们从以下显示几种产品当前库存的数据开始。

| 库存ID | 类别 | 子类别 | 产品 | 数量 |
|---|---|---|---|---|
| 1 | 家具 | 椅子 | 红色扶手椅 | 3 |
| 2 | 家具 | 椅子 | 绿色扶手椅 | 2 |
| 3 | 家具 | 书桌 | 蓝色电脑桌 | 4 |
| 4 | 纸张 | 复印纸 | 白色复印纸 | 5 |
| 5 | 纸张 | 复印纸 | 粉色复印纸 | 2 |
| 6 | 纸张 | 笔记本 | 白色笔记本纸 | 4 |

在这个例子中，每个产品都按类别和子类别进行了细分。例如，家具类别包括椅子和书桌子类别。下面的 SELECT 语句将数据按类别和子类别进行分组，并对每个组的数量进行求和。

```sql
SELECT
Category,
Subcategory,
SUM(Quantity) AS 'Quantity'
FROM Inventory
GROUP BY Category, Subcategory
ORDER BY Category, Subcategory
```

生成的输出如下：

| 类别 | 子类别 | 数量 |
|---|---|---|
| 家具 | 椅子 | 5 |
| 家具 | 书桌 | 4 |
| 纸张 | 复印纸 | 7 |
| 纸张 | 笔记本 | 4 |

到目前为止，一切正常。但如果我们还希望看到每个类别的小计以及最后的总计怎么办？换句话说，除了分组数据外，我们希望在类别每次变化时都有一行小计，并且在末尾有一行总计所有数量。这可以通过在 `GROUP BY` 子句中使用 `ROLLUP` 关键字来实现，如下所示：

```sql
SELECT
Category,
Subcategory,
SUM(Quantity) AS 'Quantity'
FROM Inventory
GROUP BY ROLLUP(Category, Subcategory)
```

`ROLLUP` 关键字是 `GROUP BY` 子句的一个扩展，用于创建小计和总计行。上述语句的输出为：

| 类别 | 子类别 | 数量 |
|---|---|---|
| 家具 | 椅子 | 5 |
| 家具 | 书桌 | 4 |
| 家具 | NULL | 9 |
| 纸张 | 复印纸 | 7 |
| 纸张 | 笔记本 | 4 |
| 纸张 | NULL | 11 |
| NULL | NULL | 20 |

可以看到，原来的四行数据中增加了三个小计和总计行。这些行在类别或子类别列中都有关键字 `NULL`。第一个小计行是第三行，显示家具类别的数量为 9。子类别显示为 `NULL`，因为我们只显示该类别的小计。第二个小计行是第六行，它汇总了纸张类别，表明有 11 件纸张物品。最后一行是总计列，它汇总了所有类别中的所有物品，表明库存中共有 20 件物品。

注意，输出中出现的 `NULL` 与我们之前看到的 `NULL` 值有些不同。在这种情况下，`NULL` 只是一个占位符，表示应用了 `ROLLUP`。

前面的语句没有包含 `ORDER BY` 子句。如果没有 `ORDER BY`，小计和总计行总是出现在每个类别之后。现在让我们在语句中添加 `ORDER BY` 来看看区别：

```sql
SELECT
Category,
Subcategory,
SUM(Quantity) AS 'Quantity'
FROM Inventory
GROUP BY ROLLUP(Category, Subcategory)
ORDER BY Category, Subcategory
```

输出为：

| 类别 | 子类别 | 数量 |
|---|---|---|
| NULL | NULL | 20 |
| 家具 | NULL | 9 |
| 家具 | 椅子 | 5 |
| 家具 | 书桌 | 4 |
| 纸张 | NULL | 11 |
| 纸张 | 复印纸 | 7 |
| 纸张 | 笔记本 | 4 |

如图所示，`ORDER BY` 子句改变了小计和总计行的位置。它们现在出现在每个类别之前，而不是之后。这是因为 `NULL` 值是最低的可能值，因此在排序序列中首先出现。

显而易见，上述例子中 `NULL` 值的使用有些晦涩，难以解释。我们现在将展示如何将这些 `NULL` 值转换为更有意义的东西。这是通过一个名为 `GROUPING` 的函数来实现的。这是一个特殊的聚合函数，与 `ROLLUP` 关键字协同工作。如将在下一节中看到的，`GROUPING` 也与 `CUBE` 关键字配合使用。以下示例增加了两列，这两列使用了 `GROUPING` 函数。为了简化问题，我们将移除 `ORDER BY` 子句。

```sql
SELECT
Category,
Subcategory,
SUM(Quantity) AS 'Quantity',
GROUPING(Category) AS 'Category Grouping',
GROUPING(Subcategory) AS 'Subcategory Grouping'
FROM Inventory
GROUP BY ROLLUP(Category, Subcategory)
```

输出为：

| 类别 | 子类别 | 数量 | 类别分组 | 子类别分组 |
|---|---|---|---|---|
| 家具 | 椅子 | 5 | 0 | 0 |
| 家具 | 书桌 | 4 | 0 | 0 |
| 家具 | NULL | 9 | 0 | 1 |
| 纸张 | 复印纸 | 7 | 0 | 0 |
| 纸张 | 笔记本 | 4 | 0 | 0 |
| 纸张 | NULL | 11 | 0 | 1 |
| NULL | NULL | 20 | 1 | 1 |

让我们检查输出，看看 `GROUPING` 函数实现了什么。该函数有一个参数，即要检查的列名，它返回 0 或 1。1 表示该行包含小计或总计，由 `GROUP BY` 子句中的 `ROLLUP` 中的同一列指定。在这个例子中，`ROLLUP` 针对的是类别和子类别。因此，针对子类别的 `GROUPING` 函数如果该行提供子类别的小计则返回 1。如果指定列不是小计行，则函数返回 0。如图所示，前一个输出中的第三行在子类别列中有 `NULL`，并在子类别分组列中有对应的值 1。

现在我们已经看到了 `GROUPING` 函数做了什么，让我们好好利用它。在下一个示例中，我们将引入一个 `CASE` 语句，将 `GROUPING` 函数的结果转换为更有意义的标签。

```sql
SELECT
  ISNULL(Category,'') AS 'Category',
  ISNULL(Subcategory,'') AS 'Subcategory',
  SUM(Quantity) AS 'Quantity',
  CASE WHEN GROUPING(Category) = 1 THEN 'Grand Total'
       WHEN GROUPING(Subcategory) = 1 THEN 'Subtotal'
       ELSE '' END AS 'Subtotal/Total'
FROM Inventory
GROUP BY ROLLUP(Category, Subcategory)
```

这会产生以下输出：

| 类别 | 子类别 | 数量 | 小计/总计 |
|---|---|---|---|
| 家具 | 椅子 | 5 | |
| 家具 | 书桌 | 4 | |
| 家具 | | 9 | 小计 |
| 纸张 | 复印纸 | 7 | |
| 纸张 | 笔记本 | 4 | |
| 纸张 | | 11 | 小计 |
| | | 20 | 总计 |

类别和子类别列中的 `ISNULL` 函数抑制了单词 `NULL` 的打印。新的小计/总计列中的 `CASE` 语句使用 `GROUPING` 函数，如果数量是小计或总计，则在该列中打印“小计”或“总计”。

还有更多事情可以做，使显示更容易理解。在下面的示例中，我们将 `CASE` 语句移动到了第一列。

```sql
SELECT
  CASE
    WHEN GROUPING(Category) = 1 THEN 'GRAND TOTAL'
    WHEN GROUPING(Subcategory) = 1 THEN 'SUBTOTAL'
    ELSE ISNULL(Category,'') END AS 'Category',
  ISNULL(Subcategory,'') AS 'Subcategory',
  SUM(Quantity) AS 'Quantity'
FROM Inventory
GROUP BY ROLLUP(Category, Subcategory)
```

现在的输出为：

| 类别 | 子类别 | 数量 |
|---|---|---|
| 家具 | 椅子 | 5 |
| 家具 | 书桌 | 4 |
| 小计 | | 9 |
| 纸张 | 复印纸 | 7 |
| 纸张 | 笔记本 | 4 |
| 小计 | | 11 |
| 总计 | | 20 |

如图所示，`CASE` 语句在类别列下，如果对应的数量是小计或总计，则打印单词“小计”或“总计”。`GROUPING` 函数用于做出此判断。

### 数据库差异：MySQL

MySQL 的 `ROLLUP` 关键字格式略有不同。等同于 SQL Server 的这一行：

```sql
GROUP BY ROLLUP(Category, Subcategory)
```

在 MySQL 中是：

```sql
GROUP BY Category, Subcategory WITH ROLLUP
```

如果使用了 `WITH ROLLUP`，MySQL 不允许使用 `ORDER BY` 子句。此外，MySQL 不支持 `GROUPING` 函数。

## 使用 CUBE 添加小计

在数据具有层次结构的情况下，`ROLLUP` 工作得很好。在前面的示例中，从类别到子类别存在自然的层次结构。因此，你可以认为这是从类别向下钻取到子类别。`ROLLUP` 关键字在每个类别上提供小计，并在最后提供总计。

然而，还有其他情况，数据不是层次结构的，但我们仍然希望添加小计行。为了说明这种场景，让我们看看以下数据。

| 销售日期 | 客户ID | 州 | 渠道 | 销售额 |
| :--- | :--- | :--- | :--- | :--- |
| 4/1/2017 | 101 | NY | 互联网 | 50 |
| 4/1/2017 | 102 | NY | 零售 | 30 |
| 4/1/2017 | 103 | VT | 互联网 | 120 |
| 4/2/2017 | 145 | VT | 零售 | 90 |
| 4/2/2017 | 180 | NY | 零售 | 300 |
| 4/2/2017 | 181 | VT | 互联网 | 130 |
| 4/2/2017 | 182 | NY | 互联网 | 520 |
| 4/2/2017 | 184 | NY | 零售 | 80 |

此数据显示了按客户和日期的销售情况，并指示了销售的州和渠道。在这个例子中，只有两个州（NY 和 VT）和两个渠道（互联网和零售）。假设我们想了解按州和渠道的总销售额。尽管我们有多个日期多个客户的销售记录，但此刻我们不需要按客户或日期进行聚合。我们可以用以下语句查看按州和渠道的总销售额：

