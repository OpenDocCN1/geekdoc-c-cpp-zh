

- 9) 研究选举人票是如何计算的，查找最新的人口普查数据，并利用这些数据编写一个选举人票计算器。你的计算器应该提示用户输入其所在州的人口，并输出该州应获得的选举人票数量。由于实际过程与其背后的纯粹数学理论相比存在一些细微例外，因此你的程序偶尔会与实际分配相差 1 张选举人票。

- 10) 编写一个程序，提示用户输入二次方程 ax^2 + bx + c = 0 的系数 a、b 和 c，并计算该方程的两个实根。你可以假设用户输入的 a、b 和 c 的值会使方程有两个不同的实根，即用户输入的值将满足 b^2 > 4ac，且 a 不等于 0。

## If 语句、Random 类与定义函数入门

## 2.1 条件执行

### 基本概念

仅使用第 1 章中介绍的语句编写的程序有一个局限性：程序中的完全相同的语句每次解释程序时都会运行。问题在于，在现实生活中，当我们执行指令时，并不总是执行相同的步骤。考虑决定是否与朋友外出的情况。如果你的作业做完了，你就想和朋友出去。但，如果作业没做完，你就不会和朋友出去。同样，在编程中，允许条件执行是有意义的。也就是说，如果某个条件为真，则执行一组语句。

### 基本 if 语句

在 Python 中，最基本的 if 语句语法如下：

```
if <Boolean Expression>:
    stmt1
    stmt2
    ...
    stmtN
stmtA
```

布尔表达式是指始终求值为 true 或 false 的表达式。关于如何创建布尔表达式的详细内容将在稍后介绍。如果该表达式求值为 true，则按顺序执行语句 stmt1 到 stmtN，随后执行 stmtA。但是，如果该表达式求值为 false，则跳过所有这些语句，然后执行 stmtA。注意：if 语句完成后，不一定非要有像 stmtA 这样的语句。

解释器根据缩进确定哪些语句位于 if 子句内部。要使一条语句被视为位于 if 内部，它必须相对于 if 语句本身向右缩进。if 内部的所有后续语句必须缩进到同一级别。

### 销售税示例再探

购买大多数商品时，价格中会加上销售税。但是，对于某些商品（例如基本食品），不会加收销售税。在此示例中，我们将提示用户输入商品价格。然后我们将询问是否要评估销售税。如果是，我们将询问销售税百分比并计算最终价格。

```
# Arup Guha
# 6/26/2012
# Sales Tax Program Revisited - conditionally charges sales tax.

def main():
    # Get the user input.
    item_price = float(input("Please enter the price of your item:\n"))
    is_taxed = input("Is your item taxed(yes,no)?\n")

    # If the item is taxed, ask the sales tax percentage and add tax.
    if is_taxed == "yes":
        tax_rate = float(input("What is the sales tax percentage?\n"))
        item_price = item_price + item_price*tax_rate/100

    # Calculate the total price and round.
    print("Your total cost is $",item_price,".",sep="")

# Start the program.
main()
```

该程序展示了我们第一个布尔表达式示例。该程序中的布尔表达式是：

```
is_taxed == "yes"
```

这就是我们检查变量 is_taxed 是否等于字符串 "yes" 的方式。如果是，则此布尔表达式求值为 true。否则，求值为 false。

因此，如果用户输入 "yes"，则会提示他们输入销售税百分比。然后变量 item_price 将被重新赋值以包含销售税。如果用户输入的不是 "yes"，则跳过这两条语句。之后，将打印变量 item_price 的值。

让我们来看看分别运行此程序两次的情况：

```
>>>
Please enter the price of your item.
10.99
Is your item taxed(yes,no)?
no
Your total cost is $10.99.
```

第一行之后，内存中的图景如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_47_0.png)

第二行之后，内存中的图景是：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_47_1.png)

此时，我们来到 if 语句。我们将变量 is_taxed 的值与字符串字面量 "yes" 进行比较，发现它们不相等。请注意，当我们输入字符串时，不需要输入双引号，但在程序中表示字符串字面量（字符串值而非字符串变量）时，我们使用匹配的双引号或匹配的单引号来表示，如前面关于 print 语句的章节中所讨论的。

由于此 if 语句求值为 false，因此缩进的以下语句将被跳过。接下来运行的语句是：

```
print("Your total cost is $",item_price,".",sep="")
```

由于此时变量 item_price 的值为 10.99，因此这就是打印的总费用。

现在，考虑程序的以下执行情况：

```
>>>
Please enter the price of your item.
10.99
Is your item taxed(yes,no)?
yes
What is the sales tax percentage?
6.5
Your total cost is $11.70435.
```

此执行在前两行代码之后的内存图景为：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_47_2.png)

此时，当我们对 if 语句中的布尔表达式求值时，发现它为 true，因为变量 is_taxed 存储的字符串是 "yes"。然后我们继续执行以下语句：

```
tax_rate = float(input("What is the sales tax percentage?\n"))
```

执行此语句后，我们的内存图景如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_48_0.png)

然后我们在 if 中执行以下语句：

```
item_price = item_price + item_price*tax_rate/100
```

item_price 当前求值为 10.99，而 item_price*tax_rate/100 等于 .71435。将两者相加，我们对赋值语句右侧求值得到 11.70435，因此执行此语句后的内存图景为：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_48_1.png)

布尔表达式的基本构建块之一是关系运算符。以下是六个关系运算符及其含义：

| 关系运算符 | 含义 |
| --- | --- |
| == | 等于 |
| != | 不等于 |
| > | 大于 |
| >= | 大于或等于 |
| < | 小于 |
| <= | 小于或等于 |

因此，在此布尔表达式中，我们正在检查变量 is_taxed 的值是否为 "yes"。请注意，检查相等性使用两个等号而不是一个。这是因为一个等号已经有明确定义的含义：赋值运算符。为变量赋值会更改其值，而检查两个表达式之间的相等性不会改变所涉及任何变量的值。

### 将小数输出格式化为特定位数

在之前的示例中，当我们打印实数时，它们会打印出许多小数位。Python 使用类似于 C 语言的方法将实数格式化为固定的小数位数。语法很奇怪，它以不同的方式使用百分号（%），而我们通常用它来取模。将变量四舍五入到两位小数的表达式是：

```
"%.2f"%var
```

其中 var 是要四舍五入的变量。以下是将此语法应用于显示四舍五入后的商品价格的示例：

```
print("Your total cost is $", "%.2f"%item_price, ",",sep="")
```

如果要显示不同的小数位数，只需更改格式字符串中的 2。（注意：那组双引号中的 f 表示 float，而 .2 表示打印小数点后两位。）

## 2.2 带 else 子句的 if 语句

在之前的示例中，如果商品需要纳税，我们想要执行一个操作，但如果不需要，我们只是想跳过该操作。然而，在许多情况下，如果某个条件为真，我们想要执行一组语句，但如果为假，我们想要执行另一组语句。

![](img/bbbd8c71a6bd5bba7787e429c04163d6_49_0.png)

