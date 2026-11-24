

| A | B | A 和 B |
|---|---|---|
| True | True | True |
| True | False | False |
| False | True | False |
| False | False | False |

| A | B | A 或 B |
|---|---|---|
| True | True | True |
| True | False | True |
| False | True | True |
| False | False | False |

| A | 非 A |
|---|---|
| True | False |
| False | True |

图 8 布尔真值表

测试条件由两部分组成，通过 and 运算符连接。每一部分都是一个可以为 true 或 false 的布尔值。如果两个单独的表达式都为 true，则组合表达式为 true。如果任一表达式为 false，则结果也为 false（参见图 8）。

Python 有两个用于组合条件的布尔运算符：and 和 or。

布尔运算符 and 和 or 的优先级低于关系运算符。因此，您可以在布尔运算符的两侧编写关系表达式，而无需使用括号。例如，在表达式中

```
temp > 0 and temp < 100
```

表达式 temp > 0 和 temp < 100 会先被求值。然后 and 运算符组合结果。（附录 B 显示了 Python 运算符及其优先级的表格。）

相反，让我们测试一下在给定温度下水是否不是液态。当温度最多为 0 或至少为 100 时，就是这种情况。使用 or 运算符组合表达式：

```
if temp < 0 or temp >= 100 :
    print("not liquid")
```

图 9 显示了这些示例的流程图。

![](img/750b92790cdabe8df976962ba8bc905d_142_0.png)

图 9 and 和 or 组合的流程图

在冰岛的这个间歇泉处，您可以看到冰、液态水和蒸汽。

![](img/750b92790cdabe8df976962ba8bc905d_143_0.png)

要反转条件，请使用 not 运算符。

有时您需要使用 not 布尔运算符来 _反转_ 条件。not 运算符接受单个条件，如果该条件为 false 则求值为 True，如果条件为 true 则求值为 False。在此示例中，如果布尔变量 not frozen 的值为 False，则会产生输出：

```
if not frozen:
    print("Not frozen")
```

表 1 说明了求值布尔运算符的其他示例。以下程序演示了布尔表达式的使用。

## ch03/compare2.py

```
##
# This program demonstrates comparisons of numbers, using Boolean expressions.
#

x = float(input("Enter a number (such as 3.5 or 4.5): "))
y = float(input("Enter a second number: "))

if x == y:
    print("They are the same.")
else:
    if x > y:
        print("The first number is larger")
    else:
        print("The first number is smaller")

print("This statement is executed.")

if -0.01 < x - y and x - y < 0.01 :
    print("The numbers are close together")

if x == y + 1 or x == y - 1 :
    print("The numbers are one apart")

if x > 0 and y > 0 or x < 0 and y < 0 :
    print("The numbers have the same sign")
else :
    print("The numbers have different signs")
```

## 程序运行

```
Enter a number (such as 3.5 or 4.5): 3.25
Enter a second number: -1.02
The first number is larger
The numbers have different signs
```

## 表 5 布尔运算符示例

| 表达式 | 值 | 注释 |
| :--- | :--- | :--- |
| 0 < 200 and 200 < 100 | False | 仅第一个条件为 true。 |
| 0 < 200 or 200 < 100 | True | 第一个条件为 true。 |
| 0 < 200 or 100 < 200 | True | or 不是“二选一”的测试。如果两个条件都为 true，结果为 true。 |
| 0 < x and x < 100 or x == -1 | (0 < x and x < 100) or x == -1 | 该运算符的优先级高于 or 运算符（参见附录 B）。 |
| not (0 < 200) | False | 0 < 200 为 true，因此其否定为 false。 |
| frozen == True | frozen | 没有必要将布尔变量与 True 进行比较。 |
| frozen == False | not frozen | 使用 not 比与 False 比较更清晰。 |

![](img/750b92790cdabe8df976962ba8bc905d_144_0.png)

- 31. 假设 x 和 y 是两个整数。如何测试它们是否都为零？
- 32. 如何测试其中是否至少有一个为零？
- 33. 如何测试是否恰好有一个为零？
- 34. not not frozen 的值是多少？
- 35. 使用 bool 类型而不是字符串 “false”/“true” 或整数 0/1 有什么优势？

立即练习 现在您可以尝试本章末尾的练习：R3.29、P3.29。

### 常见错误 3.3

![](img/750b92790cdabe8df976962ba8bc905d_144_1.png)

## 混淆 and 和 or 条件

混淆 and 和 or 条件是一种出乎意料的常见错误。如果一个值至少为 0 且最多为 100，则它介于 0 和 100 之间。如果它小于 0 或大于 100，则它不在该范围内。没有金科玉律：您只需仔细思考。

通常 and 或 or 会明确说明，那么实现起来也不算太难。但有时表述不够明确。单独的条件通常以项目符号列表的形式清晰列出，但很少说明它们应如何组合。考虑这些申报纳税表的说明。如果以下任一条件为 true，您可以申报单身申报状态：

- 您从未结过婚。
- 您在纳税年度的最后一天已合法分居或离婚。
- 您已丧偶，且未再婚。

由于如果 *任何一个* 条件为 true 则测试通过，因此必须使用 or 组合条件。否则，相同的说明指出，如果以下所有五个条件都为 true，您可以使用更有利的“已婚联合申报”状态：

- 您的配偶去世不到两年，且您未再婚。
- 您有一个可以作为受赡养人申报的子女。
- 该子女在整个纳税年度都住在您家中。
- 您为该子女的家庭开支支付了超过一半的费用。
- 您在配偶去世的那一年与配偶共同申报了报税表。

由于测试通过需要所有条件都为 true，因此必须使用 and 运算符组合它们。

![](img/750b92790cdabe8df976962ba8bc905d_145_0.png)

## 可读性

程序不仅仅是供计算机执行的指令。程序实现了算法，并且通常会被其他人阅读。因此，您的程序不仅要正确，还要易于他人阅读。虽然许多程序员只关注代码的可读布局，但语法的选择也会影响可读性。

为了帮助编写可读代码，您在逻辑表达式中永远不应与布尔字面量（True 或 False）进行比较。例如，考虑此 if 语句中的表达式：

```
if frozen == False :
    print("Not frozen")
```

阅读此代码的人可能会困惑于什么条件会导致执行 if 语句。相反，您应该使用更可接受的形式

```
if not frozen :
    print("Not frozen")
```

这更易于阅读，并明确说明了条件。

为包含布尔值的变量选择适当的名称也很重要。选择 done 或 valid 这样的名称，以便在变量设置为 True 或 False 时清楚应采取什么操作。

![](img/750b92790cdabe8df976962ba8bc905d_145_1.png)

## 链式关系运算符

在数学中，组合多个关系运算符来将变量与多个值进行比较是非常常见的。例如，考虑表达式

```
0 <= value <= 100
```

Python 也允许您以这种方式链式使用关系运算符。在求值表达式时，Python 解释器会自动插入布尔运算符 and 以形成两个独立的关系表达式

```
value >= 0 and value <= 100
```

关系运算符可以任意链式使用。例如，表达式 a < x > b 完全合法。它与 a < x and x > b 的含义相同。换句话说，x 必须同时大于 a 和 b。

大多数编程语言不允许以这种方式组合多个关系运算符；它们需要显式的布尔运算符。因此，在刚开始学习编程时，显式插入布尔运算符是一种良好的做法。这样，如果您稍后需要更改

