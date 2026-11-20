

这种方法可行，但我建议避免使用。如果你使用换行和缩进来突出类的结构，你的类会更容易理解。

## if-else 语句

if-else 语句在基本 if 语句的基础上增加了一个额外元素：当布尔表达式不为真时执行的语句或代码块。其基本格式为

```
if (boolean-expression)
    statement
else
    statement
```

这是一个示例：

```
double commissionRate;
if (salesTotal < 10000.0)
    commissionRate = 0.02;
else
    commissionRate = 0.05;
```

在此示例中，如果销售总额小于或等于 10,000 美元，佣金率设置为 2%。如果销售总额大于 10,000 美元，佣金率设置为 5%。图 4-2 显示了此 if-else 语句的流程图。

![](img/a7a3ea72276c112c1453bb006c12f3e8_151_0.png)

在某些情况下，你可以通过巧妙重新安排代码来避免使用 if-else 语句的 else 部分。此代码与前面的 if-else 语句效果相同：

```
double commissionRate = 0.05;
if (salesTotal <= 10000.0)
    commissionRate = 0.02;
```

你可以在 if-else 语句的任一语句或两个语句中使用代码块。以下是两个语句均为代码块的 if-else 语句示例：

```
double commissionRate;
if (salesTotal <= 10000.0)
{
    commissionRate = 0.02;
    levelCount++;
}
else
{
    commissionRate = 0.05;
    level2Count++;
}
```

### 嵌套 if 语句

if-else 语句的 if 或 else 部分中放置的语句可以是任何类型的 Java 语句，包括另一个 if 或 if-else 语句。这种安排称为 *嵌套*，包含另一个 if 或 if-else 语句的 if 或 if-else 语句称为 *嵌套 if 语句*。

嵌套 if 语句的一般形式如下：

```
if (expression-1)
    if (expression-2)
        statement-1
    else
        statement-2
else
    if (expression-3)
        statement-3
    else
        statement-4
```

在此示例中，首先对 expression-1 求值。如果其结果为 true，则对 expression-2 求值。如果该表达式为 true，则执行 statement-1；否则执行 statement-2。但如果 expression-1 为 false，则对 expression-3 求值。如果 expression-3 为 true，则执行 statement-3；否则执行 statement-4。

包含在另一个 if 语句中的 if 语句称为 *内部 if 语句*，而包含另一个 if 语句的 if 语句称为 *外部 if 语句*。因此，在前面的示例中，测试 expression-1 的 if 语句是外部 if 语句，测试 expression-2 和 expression-3 的 if 语句是内部 if 语句。

**提示** 嵌套可以根据需要尽可能复杂，但请尽量保持简单。此外，请务必使用缩进来指示嵌套语句的结构。

假设你的公司有两类销售代表（第 1 类和第 2 类），这些代表根据以下表格，对低于 10,000 美元和高于 10,000 美元的销售获得不同的佣金：

| 销售额 | 第 1 类 | 第 2 类 |
|---|---|---|
| $0 到 $9,999 | 2% | 2.5% |
| $10,000 及以上 | 4% | 5% |

你可以使用嵌套 if 语句实现此佣金结构：

```
if (salesClass == 1)
    if (salesTotal < 10000.0)
        commissionRate = 0.02;
    else
        commissionRate = 0.04;
else
    if (salesTotal < 10000.0)
        commissionRate = 0.025;
    else
        commissionRate = 0.05;
```

此示例假设如果 salesClass 变量不是 1，则必须是 2。如果不是这种情况，你需要为第 2 类销售代表使用额外的 if 语句：

```
if (salesClass == 1)
    if (salesTotal < 10000.0)
        commissionRate = 0.02;
    else
        commissionRate = 0.04;
else if (salesClass == 2)
    if (salesTotal < 10000.0)
        commissionRate = 0.025;
    else
        commissionRate = 0.05;
```

请注意，我将这个额外的 if 语句放在 else 关键字的同一行上。这是一种常见做法，适用于一种称为 else-if 语句的特殊嵌套 if 语句形式。你将在下一节了解更多关于这种嵌套类型的信息。

当然，你也可以只使用一对独立的 if 语句，如下所示：

```
if (salesClass == 1)
    if (salesTotal < 10000.0)
        commissionRate = 0.02;
    else
        commissionRate = 0.04;
if (salesClass == 2)
    if (salesTotal < 10000.0)
        commissionRate = 0.025;
    else
        commissionRate = 0.05;
```

结果相同。然而，这种特定技术只有在 if 语句本身不更改被测试变量时才有效。如果第一个 if 语句确实更改了 salesClass 变量的值，则此语句无效。

请注意，你也可以通过在外部 if 语句中测试销售级别，在内部语句中测试销售代表的类别来实现佣金结构：

```
if (salesTotal < 10000)
    if (salesClass == 1)
        commissionRate = 0.02;
    else
        commissionRate = 0.04;
else
    if (salesClass == 1)
        commissionRate = 0.025;
    else
        commissionRate = 0.05;
```

使用嵌套 if 和 else 语句时要小心，因为很容易得到与预期不符的语句。关键在于了解 Java 如何将 else 关键字与 if 语句配对。规则实际上非常简单：每个 else 关键字都与最近的尚未与 else 关键字配对的 if 语句匹配。

![](img/a7a3ea72276c112c1453bb006c12f3e8_154_0.png)

抱歉——你不能通过使用缩进来诱使 Java 以不同方式配对 if 和 else 关键字。假设第 2 类销售代表不获得任何佣金，因此前面示例中的内部 if 语句不需要 else 语句。你可能会想使用以下代码来计算佣金率：

```
if (salesTotal < 10000)
    if (salesClass == 1)
        commissionRate = 0.02;
else
    if (salesClass == 1)
        commissionRate = 0.025;
```

抱歉——这行不通。缩进会造成 else 关键字与第一个 if 语句配对的印象，但实际上，它与第二个 if 语句配对。结果，对于 10,000 美元或更多的销售，未设置任何销售佣金率。

此问题有两种解决方案。第一种也是首选的解决方案是使用花括号来澄清结构：

```
if (salesTotal < 10000)
{
    if (salesClass == 1)
        commissionRate = 0.02;
}
else
{
    if (salesClass == 1)
        commissionRate = 0.025;
}
```

另一种解决方案是向第一个内部 if 语句添加一个指定空语句（仅一个分号）的 else 语句：

```
if (salesTotal < 10000)
    if (salesClass == 1)
        commissionRate = 0.02;
    else ;
else
    if (salesClass == 1)
        commissionRate = 0.025;
```

空 else 语句与内部 if 语句配对，因此第二个 else 关键字正确地与外部 if 语句配对。

## else-if 语句

嵌套 if 语句的一种常见模式是有一系列 if-else 语句，每个 else 部分中包含另一个 if-else 语句：

```
if (expression-1)
    statement-1
else if (expression-2)
    statement-2
else if (expression-3)
    statement-3
```

这些语句有时被称为 *else-if 语句*，尽管该术语是非官方的。从官方角度来看，所发生的只是 else 部分中的语句碰巧是另一个 if 语句——因此此语句只是一种嵌套 if 语句。然而，这是一种特别有用的嵌套形式。

假设你想根据销售总额分配四个佣金率，依据如下表格：

| 销售额 | 佣金 |
|---|---|
| 超过 $10,000 | 5% |
| $5,000 到 $9,999 | 3.5% |
| $1,000 到 $4,999 | 2% |
| 低于 $1,000 | 0% |

你可以轻松实现一系列 else-if 语句：

```
if (salesTotal >= 10000.0)
    commissionRate = 0.05;
else if (salesTotal >= 5000.0)
    commissionRate = 0.035;
else if (salesTotal >= 1000.0)
    commissionRate = 0.02;
else
    commissionRate = 0.0;
```

图 4-3 显示了此一系列 else-if 语句的流程图。

