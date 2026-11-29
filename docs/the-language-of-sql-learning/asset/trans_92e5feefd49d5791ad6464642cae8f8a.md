

### ORDER BY 子句中的条件逻辑

如本章开头所述，CASE 表达式可以用在 SELECT 语句的许多地方。为了说明它在 ORDER BY 子句中的用法，我们假设有一张表，其中包含美国和加拿大的城市。在这种情况下，美国的州和加拿大的省分别用不同的列来表示。数据可能如下所示：

| CityID | Country | State | Province | City |
|---|---|---|---|---|
| 1 | US | VT |  | Burlington |
| 2 | CA |  | QC | Montreal |
| 3 | US | CO |  | Denver |
| 4 | US | CO |  | Boulder |
| 5 | CA |  | AB | Edmonton |

本例的目标是首先按国家排序，然后按州或省排序，最后按城市排序。实现这一目标的语句如下：

```sql
SELECT *
FROM NorthAmerica
ORDER BY
Country,
CASE Country
WHEN 'US' THEN State
WHEN 'CA' THEN Province
ELSE State
END,
City
```

该语句的输出为：

| CityID | Country | State | Province | City |
|---|---|---|---|---|
| 5 | CA |  | AB | Edmonton |
| 2 | CA |  | QC | Montreal |
| 4 | US | CO |  | Boulder |
| 3 | US | CO |  | Denver |
| 1 | US | VT |  | Burlington |

CASE 表达式对 Country 列求值，以判断它是 US 还是 CA。如果是美国的数据，则使用 State 列进行排序；如果是加拿大，则使用 Province 列。这样，该语句先按国家排序，再按州或省排序，最后按城市排序。

### WHERE 子句中的条件逻辑

正如 CASE 表达式可以放在*列清单*中一样，它也可以放在 WHERE 条件中的某个表达式里。在本例中，我们假设有如下客户数据：

| CustomerID | Sex | Age | Income |
| :--- | :--- | :--- | :--- |
| 1 | M | 55 | 80000 |
| 2 | F | 25 | 65000 |
| 3 | M | 35 | 40000 |
| 4 | F | 42 | 90000 |
| 5 | F | 27 | 25000 |

目标是选出满足一组复杂的人口统计与收入要求的客户。如果是男性且年龄至少 50 岁，则收入必须达到 75000 才符合条件。如果是女性且年龄至少 35 岁，则收入必须达到 60000 才符合条件。其他所有人都必须收入至少为 50000 才符合条件。下面这条语句使用 CASE 语句来指定这些条件：

```sql
SELECT *
FROM CustomerList
WHERE Income >
CASE
WHEN Sex = 'M' AND Age >= 50 THEN 75000
WHEN Sex = 'F' AND Age >= 35 THEN 60000
ELSE 50000
END
```

注意，整个 CASE 表达式只替换了 WHERE 子句中条件的一部分。一般形式下，WHERE 子句为：

*WHERE Income > CASE_Expression*

CASE 表达式提供了在选择逻辑中与 Income 进行比较的值。执行该语句时，检索到的数据为：

| CustomerID | Sex | Age | Income |
| :--- | :--- | :--- | :--- |
| 1 | M | 55 | 80000 |
| 2 | F | 25 | 65000 |
| 4 | F | 42 | 90000 |

### 展望未来

CASE 表达式是一个强大的工具，它让你能够把逻辑注入 SQL 语句中的各种元素。本章中，我们看到了 CASE 表达式在 SELECT 列清单以及 ORDER BY 和 WHERE 子句中的用法。在后续章节中，我们将说明 CASE 表达式在其他场合的用法，例如在 GROUP BY 和 HAVING 子句中。

CASE 表达式有两种基本形式：*简单*（simple）形式和*搜索*（searched）形式。简单形式的一个典型用途是为取值晦涩的数据项提供转换。搜索形式则允许表达更复杂的逻辑。

在下一章“汇总数据”中，我们将把注意力转向把数据划分成组、并用各种统计量汇总这些组内值的方法。回到第 4 章“使用函数”，我们讨论过标量函数。下一章将介绍另一种函数，称为*聚合函数*。这些聚合函数让我们能以许多有用的方式汇总数据。例如，我们将能够查看任意一组订单，并确定订单数量、订单的总金额以及平均订单规模。这些技术将使你超越对明细数据的呈现，在交付汇总信息时真正为用户创造价值。

## 9 汇总数据

**本章引入的关键字**

`DISTINCT` · `SUM` · `AVG` · `MIN` · `MAX` · `COUNT` · `GROUP BY` · `HAVING` · `ROW_NUMBER` · `RANK` · `DENSE_RANK` · `NTILE` · `OVER` · `PARTITION BY`

到目前为止，我们使用过的所有计算、函数和 CASE 表达式都只改变了单个列的值。我们检索到的行与底层数据库表中的行相对应。现在我们要转向各种汇总数据的方法，即合并多行中的值。

通常与这类工作相关的计算机术语是聚合（aggregation），意思是“合并成组”。聚合和汇总数据的能力，是从单纯展示数据迈向接近真正信息的关键。当用户在报表中查看汇总数据时，其中会带有一点魔力。汇总的能力提供了从数据库海量数据中提取真实含义的机会，从而获得对其整体含义更清晰的图景。

### 消除重复

尽管它并不提供真正的聚合，但汇总数据最基本的方式是消除重复。SQL 的 DISTINCT 关键字提供了一种从输出中移除重复值的简便方法。下面是 DISTINCT 关键字的一个示例，与下面的 SongTitles 表一起使用：

| SongID | Artist | Album | Title |
| :--- | :--- | :--- | :--- |
| 1 | The Beatles | Revolver | Yellow Submarine |
| 2 | The Beatles | Revolver | Eleanor Rigby |
| 3 | The Beatles | Abbey Road | Here Comes the Sun |
| 4 | The Rolling Stones | Beggar's Banquet | Sympathy for the Devil |
| 5 | The Rolling Stones | Let It Bleed | Gimme Shelter |
| 6 | Paul McCartney | Ram | Too Many People |

假设我们想看到表中艺术家的列表。可以用下面的语句实现：

```sql
SELECT
DISTINCT
Artist
FROM SongTitles
ORDER BY Artist
```

结果为：

| Artist |
| --- |
| Paul McCartney |
| The Beatles |
| The Rolling Stones |

DISTINCT 关键字总是紧跟在 SELECT 关键字之后。DISTINCT 关键字指定只返回其后*列清单*的唯一值。在本例中只有三位艺术家，因此只返回三行。如果我们想看到艺术家和专辑的唯一组合，可以执行：

```sql
SELECT
DISTINCT
Artist,
Album
FROM SongTitles
ORDER BY Artist, Album
```

结果将是：

| Artist | Album |
| --- | --- |
| Paul McCartney | Ram |
| The Beatles | Abbey Road |
| The Beatles | Revolver |
| The Rolling Stones | Beggar's Banquet |
| The Rolling Stones | Let It Bleed |

注意，尽管表中有两首歌来自 Revolver 专辑，但它只列出了一次。这是因为 DISTINCT 关键字只考虑所列列中的值。

