
如果 IF 关键字后面的条件求值为 True，则执行 THEN 关键字后面的命令块。如果条件不求值为 True，则执行 ELSE 关键字后面的命令块。ENDIF 关键字表示结构的结束。此结构非常适合任何二选一的决策。对于可能有多于两种可能结果的决策，此结构效果不佳。

![](img/53aa434bb0522d8a751315156b105fa3_213_0.png)

大多数完整的语言都有 CASE 语句，用于处理基于条件的多于两个可能值而可能需要执行多于两个任务的情况。

SQL 既有 CASE 语句，也有 CASE 表达式。CASE 表达式只是语句的一部分，而非独立的语句。在 SQL 中，你可以将 CASE 表达式放置在几乎任何允许使用值的位置。在运行时，CASE 表达式求值为一个值。SQL 的 CASE 语句不求值为一个值；相反，它执行一组语句。

CASE 表达式逐行搜索表，每当列表中的某个条件为 True 时，就采用指定结果的值。如果某行的第一个条件不满足，则测试第二个条件——如果为 True，则将为其指定的结果赋给表达式，依此类推，直到处理完所有条件。如果未找到匹配项，则表达式采用 NULL 值。处理随后移到下一行。

可以以下列两种方式使用 CASE 表达式：

- **将表达式与搜索条件一起使用。** CASE 在表中搜索指定条件为 True 的行。如果 CASE 发现表行的搜索条件为 True，则包含 CASE 表达式的语句会对该行进行指定更改。
- **将表达式用于将表字段与指定值进行比较。** 包含 CASE 表达式的语句的结果取决于表字段中几个指定值中哪个等于每个表行。

接下来的两个部分，“将 CASE 与搜索条件一起使用”和“将 CASE 与值一起使用”，有助于澄清这些概念。在第一部分中，两个示例将 CASE 与搜索条件一起使用。一个示例基于条件搜索表并更改表值。第二部分探讨了 CASE 值形式的两个示例。

## 将 CASE 与搜索条件一起使用

使用 CASE 表达式的一种强大方式是搜索表中指定搜索条件为 True 的行。如果以这种方式使用 CASE，则表达式使用以下语法：

```
CASE
WHEN condition1 THEN result1
WHEN condition2 THEN result2
...
WHEN conditionn THEN resultn
ELSE resultx
END
```

CASE 检查第一个符合条件的行（如果有，则是满足封闭 WHERE 子句条件的第一行），以查看 condition1 是否为 True。如果是，CASE 表达式接收 result1 的值。如果 condition1 不是 True，CASE 会对该行评估 condition2。如果 condition2 为 True，CASE 表达式接收 result2 的值，依此类推。如果所有列出的条件都不是 True，CASE 表达式接收 resultx 的值。ELSE 子句是可选的。如果表达式没有 ELSE 子句且所有指定条件都不是 True，则表达式接收 null 值。包含 CASE 表达式的 SQL 语句在对表中的第一个符合条件的行应用自身并采取适当操作后，会处理下一行。此序列持续进行，直到 SQL 语句完成对整个表的处理。

## 基于条件更新值

由于可以在几乎任何允许使用值的位置将 CASE 表达式嵌入 SQL 语句，因此该表达式提供了极大的灵活性。例如，你可以在 UPDATE 语句中使用 CASE 来更改表值——基于某些条件。请考虑以下示例：

```
UPDATE FOODS
SET RATING = CASE
WHEN FAT < 1
THEN 'very low fat'
WHEN FAT < 5
THEN 'low fat'
WHEN FAT < 20
THEN 'moderate fat'
WHEN FAT < 50
THEN 'high fat'
ELSE 'heart attack city'
END ;
```

该语句按顺序评估 WHEN 条件，直到返回第一个 True 值，之后语句忽略其余条件。

第 8 章中的表 8-2 显示了 100 克某些食物的脂肪含量。存储此信息的数据库表可以包含 RATING 列，以快速评估脂肪含量的含义。如果在第 8 章的 FOODS 表上运行前面的 UPDATE，该语句将芦笋赋值为极低脂肪，将鸡肉赋值为低脂肪，并将烤杏仁归入心脏病发作之城类别。

## 避免导致错误的条件

CASE 的另一项有价值用途是异常避免——检查会导致错误的条件。

考虑一个确定销售人员薪酬的案例。按纯佣金制向销售人员支付薪酬的公司通常会通过向新员工支付未来预期佣金的预付款来支付他们的薪酬。在以下示例中，新销售人员获得佣金预付款；随着其佣金增加，预付款逐渐取消：

```
UPDATE SALES_COMP
SET COMP = COMMISSION + CASE
    WHEN COMMISSION > DRAW
    THEN 0
    WHEN COMMISSION < DRAW
    THEN DRAW
END ;
```

如果销售人员的佣金为零，此示例中的结构会避免除以零的操作，如果允许发生，该操作会导致错误。如果销售人员的佣金非零，则总薪酬为佣金加上按佣金大小成比例减少的预付款。

CASE 表达式中的所有 THEN 表达式必须属于同一类型——全部为数值、全部为字符或全部为日期。CASE 表达式的结果也属于同一类型。

## 将 CASE 与值一起使用

如果要将测试值与一系列其他值进行相等性比较，可以使用 CASE 表达式的更紧凑形式。如果表中某列包含有限数量的值，并且你想将相应的结果值关联到这些列值中的每一个，则此形式在 SELECT 或 UPDATE 语句中很有用。如果以这种方式使用 CASE，则表达式具有以下语法：

```
CASE test_value
WHEN value1 THEN result1
WHEN value2 THEN result2
...
WHEN value1 THEN result1
ELSE result2
END
```

如果测试值（test_value）等于 value1，则表达式采用 result1 的值。如果 test_value 不等于 value1 但等于 value2，则表达式采用 result2 的值。表达式依次尝试每个比较值，一直到 value_n，直到找到匹配项。如果没有比较值等于测试值，则表达式采用 resultx 的值。同样，如果没有可选的 ELSE 子句且没有比较值与测试值匹配，则表达式接收 null 值。

要了解值形式的工作原理，请考虑一种情况：你有一个包含各种军官姓名和军衔的表。你想列出姓名，并在每个军衔前加上正确的缩写。以下语句可以完成此任务：

```
SELECT CASE RANK
WHEN 'general' THEN 'Gen.'
WHEN 'colonel' THEN 'Col.'
WHEN 'lieutenant colonel' THEN 'Lt. Col.'
WHEN 'major' THEN 'Maj.'
WHEN 'captain' THEN 'Capt.'
WHEN 'first lieutenant' THEN '1st. Lt.'
WHEN 'second lieutenant' THEN '2nd. Lt.'
ELSE NULL
END
LAST_NAME
FROM OFFICERS ;
```

结果是类似于以下示例的列表：

```
Capt. Midnight
Col. Sanders
Gen. Washington
Maj. Disaster
Nimitz
```

切斯特·尼米茨是二战期间美国海军的一名上将。因为他的军衔未在 CASE 表达式中列出，ELSE 子句未为他提供头衔。

另举一例，假设午夜上尉晋升为少校，你希望相应地更新 OFFICERS 数据库。假设变量 officer_last_name 包含值 'Midnight'，且变量 new_rank 包含整数（4），该整数根据以下表格对应于午夜的新军衔。
