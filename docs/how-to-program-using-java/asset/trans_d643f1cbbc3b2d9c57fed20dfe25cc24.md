

但是 switch 语句可以更优雅、更整洁。不过，在使用其中任何一种语句之前，你需要理解 true 和 false 的概念，以及这些值如何存储在布尔变量中并表达出来。

## 真与假

有些陈述总是要么为真，要么为假。以下是一些示例：

- **为真的陈述**
- 埃尔维斯是一只鸭子。
- 土豆生长在地下。
- 圣诞节是12月25日。
- 鸭子生活在池塘里，吃软体动物。

- **为假的陈述**
- 埃尔维斯是一只长臂猿。
- 土豆长在树上。
- 圣诞节是6月14日。
- 鸭子生活在地下，吃咖喱。

所有陈述要么为真，要么为假。它们必须二选一。无论发生什么，它们的“真实性”永远不会改变。

有些陈述更复杂。有些陈述有时为真，有时为假。它们总是二选一，当然永远不会两者皆是。以下是一些示例：

- 埃尔维斯正在他的池塘里游泳。
- 我厨房里有一些土豆。
- 明天是圣诞节。
- 池塘里有六只鸭子，它们都在吃软体动物。

在任何时刻，这些陈述要么为真，要么为假。它们的“真实性”取决于某个条件：

- 埃尔维斯可能正在他的池塘里游泳，也可能不在。
- 我厨房里可能有一些土豆，也可能已经用完了。
- 明天可能是圣诞节，也可能是六月中旬。
- 池塘里可能有六只鸭子，但可能会有更多鸭子到来，或者有些鸭子可能会离开。在那里的鸭子可能在吃软体动物，或者其中一些或全部可能停止吃。这里实际上有两个条件——池塘里的鸭子数量，以及它们是否在吃软体动物。

为了确定陈述的“真实性”，每种情况下都需要测试这个条件。这个测试可以用伪代码表示，例如：

```
IF IT IS DECEMBER 24TH TODAY THEN
IT IS CHRISTMAS DAY TOMORROW
OTHERWISE
IT IS NOT CHRISTMAS DAY TOMORROW
END IF
```

或者：

```
IF IT IS DECEMBER 24TH TODAY THEN
    IT IS TRUE THAT IT IS CHRISTMAS DAY TOMORROW
OTHERWISE
    IT IS FALSE THAT IT IS CHRISTMAS DAY TOMORROW
END IF
```

或者更一般地说：

```
IF THE CONDITION IS TRUE THEN
    THE STATEMENT IS TRUE
OTHERWISE
    THE STATEMENT IS FALSE
END IF
```

这完全没有歧义：条件要么为真，要么为假，因此陈述也是如此。两者都不可能既为真又为假，也不可能有其他值。

## 布尔变量和运算符

在 Java 中，布尔变量是可以存储两个值之一（`true` 或 `false`）的变量。数据类型是 `boolean`，声明方式与所有其他变量相同。

```
boolean finished;
```

布尔变量只能被赋予两个可能值之一：

```
finished = true;
finished = false;
```

单独使用布尔变量的用途非常有限，这就是迄今为止我们没有使用它们的原因。不可能从用户键盘读取它们的值，也不可能直接输出它们的值。它们的威力在于用于 *布尔表达式* 中。

更熟悉的数值类型的变量有一系列可与之配合使用的运算符。你已经看到（并且希望编写过）许多程序，其中整数和浮点数值被相加、相减、相乘和相除。这些运算符也有一组运算符；它们的名称与这些类型的布尔运算符相似，但现在学习的是逻辑运算。这些运算符允许基于数学逻辑原理以各种方式组合布尔变量和值。你很可能在数学课程中遇到过它们。1

1 你也可能在计算机硬件或电子课程中遇到过它们。组合布尔运算实际上与在电路中用“门”组合电流是一样的。

有三个基本的布尔运算符：

“与”运算符组合两个布尔值，当且仅当两个值都为真时结果才为真。布尔表达式通常写成真值表——以下是“与”运算符的真值表。

| First | Second | First and Second |
|---|---|---|
| false | false | false |
| false | true | false |
| true | false | false |
| true | true | true |

| 第一个 | 第二个 | 第一个与第二个 |
|---|---|---|
| 假 | 假 | 假 |
| 假 | 真 | 假 |
| 真 | 假 | 假 |
| 真 | 真 | 真 |

“或”运算符组合两个布尔值，当且仅当两个值中的一个（或两个）为真时结果才为真：

| First | Second | First or Second |
|---|---|---|
| false | false | false |
| false | true | true |
| true | false | true |
| true | true | true |

| 第一个 | 第二个 | 第一个或第二个 |
|---|---|---|
| 假 | 假 | 假 |
| 假 | 真 | 真 |
| 真 | 假 | 真 |
| 真 | 真 | 真 |

“非”运算符只接受一个布尔值并将其反转。如果原始值为假，则结果为真，反之亦然：

| Original | not Original |
|---|---|
| false | true |
| true | false |

| 原始值 | 非原始值 |
|---|---|
| 假 | 真 |
| 真 | 假 |

这三个运算符在 Java 中具有以下符号：

| and | && |
| or | || |
| not | ! |

| 与 | && |
| 或 | || |
| 非 | ! |

“或”使用的符号是“管道”符号，你可能以前没见过。它通常位于英国键盘的 z 键左侧，或者就在 TAB 键上方。你的键盘上可能是两条中间有间隔的垂直线。

“非”的符号是感叹号。出于计算圈中不太清楚的原因，它通常读作“bang”。

接受两个值的两个运算符（“与”和“或”）的用法与数值数据类型的类似数学运算符大致相同。

“非”运算符只需添加在变量标识符之前：

```
boolean conditionOne = true;
boolean conditionTwo = false;

// (conditionOne && conditionTwo) is false
// (conditionOne || conditionTwo) is true
// !conditionOne is false, !conditionTwo is true
```

以这种方式表达的布尔值是使用条件语句的关键。

## 比较运算符

使用条件语句的关键在于它们提供了比较两个值的能力。必须将给定值与某个预期值进行比较，以构建一个表达式，然后可用于确定条件是真还是假。这种比较需要一些运算符。

Java 中提供了以下运算符。其中大多数运算符的符号和含义与你可能从数学中熟悉的大致相同。

| Symbol | Meaning |
| :--- | :--- |
| == | equal to |
| != | not equal to |
| > | greater than |
| < | less than |
| >= | greater than or equal to |
| <= | less than or equal to |

| 符号 | 含义 |
| :--- | :--- |
| == | 等于 |
| != | 不等于 |
| > | 大于 |
| < | 小于 |
| >= | 大于或等于 |
| <= | 小于或等于 |

一个常见的错误是将“等于”比较运算符 == 与赋值运算符 = 混淆。你已被警告！记住，区分两者的一个好方法是养成将赋值运算符读作“变为”或“被赋值”的习惯，而不是可能具有误导性的“等于”。出于同样的原因，你可能希望将比较运算符读作“与……相同”。

每个运算符的含义应该都很明显，但本示例代码对它们进行了说明：

```
int first, second;
first = 10; // first is assigned 10
second = 20; // second assigned 20
// first == 10 this is true, first equals 10
// first == second this is false, first does not equal second
// second = 10 this is true, second does not equal 10
// first > 0 this is true, first is greater than 0
// second < 0 this is false, second is not less than 0
// first < 20 this is also false, second is not less than 20
// second <= 20 this is true, second is equal to 20
// first >= 10 this is true, first is equal to 10
```

这些比较中的每一个本身实际上都是一个布尔值（或者更准确地说，是一个布尔表达式）；每一个要么为真，要么为假。这意味着可以将这样的比较赋值给布尔变量。例如：

```
int first = 10;
boolean firstIsTen;
firstIsTen = (first == 10); // assigns true
```

