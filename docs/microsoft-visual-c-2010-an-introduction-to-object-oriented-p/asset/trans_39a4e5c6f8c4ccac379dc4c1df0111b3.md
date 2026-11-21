

在“方法简介”章节中，你将学习方法，避免像这里所示的重复代码。

```
Console.Write("Enter an integer ");
numberString = Console.ReadLine();
num1 = Convert.ToInt32(numberString);
Console.Write("Enter an integer ");
numberString = Console.ReadLine();
num2 = Convert.ToInt32(numberString);
Console.Write("Enter an integer ");
numberString = Console.ReadLine();
num3 = Convert.ToInt32(numberString);
```

- 4. 如果第一个数字和第二个数字相等，则有两种可能性：要么第一个数字也等于第三个数字，在这种情况下三个数字都相等；要么第一个数字不等于第三个数字，在这种情况下只有前两个数字相等。插入以下代码：

```
if(num1 == num2)
if(num1 == num3)
Console.WriteLine("All three numbers are equal");
else
Console.WriteLine("First two are equal");
```

- 5. 如果前两个数字不相等，但第一个和第三个数字相等，则显示适当的消息。为清晰起见，else 应垂直对齐于 if(num1 == num2) 下方。

```
else
if(num1 == num3)
Console.WriteLine("First and last are equal");
```

- 6. 当 num1 和 num2 不相等，且 num1 和 num3 不相等，但 num2 和 num3 相等时，显示适当的消息。为清晰起见，else 应垂直对齐于 if(num1 == num3) 下方。

```
else
if(num2 == num3)
Console.WriteLine("Last two are equal");
```

- 7. 最后，如果没有任何一对（num1 和 num2、num1 和 num3，或 num2 和 num3）相等，则显示适当的消息。为清晰起见，else 应垂直对齐于 if(num2 == num3) 下方。

```
else
Console.WriteLine
("No two numbers are equal");
```

- 8. 为 Main() 方法添加一个右花括号，为类添加一个右花括号。

- 9. 将文件另存为 CompareThreeNumbers.cs。编译程序，然后多次执行它，在提示时提供不同的相等和不相等整数组合。图 4-25 显示了该程序的多次执行情况。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_200_0.png)

图 4-25 CompareThreeNumbers 程序的多次执行情况

## 使用 AND 和 OR 逻辑

在接下来的步骤中，你将创建一个交互式程序，允许你亲自测试 AND 和 OR 逻辑。该程序决定是否对运输收取运费。如果客户居住在 Zone 1 或 Zone 2，则运输免费，前提是订单中的箱子数量少于十个。如果客户居住在其他区域，或者订单太大，则会收取运费。首先，你将创建一个逻辑不正确的程序；然后你将修复它，以演示在组合 AND 和 OR 时正确使用括号。

要创建运费程序：

- 1. 在文本编辑器中打开一个新文件，输入程序的前几行。为 ZONE1、ZONE2 和 LOWQUANTITY 限制定义常量，以及保存客户输入字符串的变量，该字符串将转换为运输的区域和箱子数量。

```
using System;
public class DemoORAndWrongLogic
{
   public static void Main()
   {
      const int ZONE1 = 1, ZONE2 = 2;
      const int LOWQUANTITY = 10;
      string inputString;
      int quantity;
      int deliveryZone;
```

- 2. 输入向用户描述运费标准的语句，并接受客户运输区域和运输尺寸的键盘输入值。

```
Console.WriteLine("Delivery is free for zone {0} or {1}",
ZONE1, ZONE2);
Console.WriteLine("when the number of boxes is less than {0}",
LOWQUANTITY);
Console.WriteLine("Enter delivery zone ");
inputString = Console.ReadLine();
deliveryZone = Convert.ToInt32(inputString);
Console.WriteLine
("Enter the number of boxes in the shipment");
inputString = Console.ReadLine();
quantity = Convert.ToInt32(inputString);
```

- 3. 编写一个复合 if 语句，它似乎测试客户是否居住在 Zone 1 或 Zone 2，并且运输包含少于十个箱子。

```
if(deliveryZone == ZONE1 || deliveryZone == ZONE2 &&
quantity < LOWQUANTITY)
Console.WriteLine("Delivery is free");
else
Console.WriteLine("A delivery charge applies");
```

- 4. 为 Main() 方法和类添加右花括号，并将文件另存为 DemoORAndANDWrongLogic.cs。编译并执行程序。输入区域和运输尺寸的值。程序似乎运行正确，直到你为 Zone 1 输入超过九个箱子的运输。这样的运输不应该免费，但输出表明它是免费的。图 4-26 显示了输出。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_201_0.png)

图 4-26 DemoORAndANDWrongLogic 程序的示例执行

- 5. 要解决此问题，在 Main() 方法的 if 语句中，在表达式 deliveryZone == ZONE1 || deliveryZone == ZONE2 周围插入括号。将类名更改为 DemoORAndAND（删除 WrongLogic）。将程序的新版本另存为 DemoORAndAND.cs。当你编译并执行此版本的程序时，区域和数量值的每种组合都应该正确工作。图 4-27 显示了 Zone 1 交付 20 个箱子时的输出。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_202_0.png)

图 4-27 用户输入 1 和 20 时 DemoORAndAND 程序的输出

## 章节摘要

- 流程图是一种图形工具，可帮助你理解程序的逻辑。决策结构是基于程序中某个值在备选行动方案之间进行选择的结构。

- 你使用 if 语句来做出单一备选决策。if 语句采用以下形式：

```
if(expression)
statement;
```

当你想要有条件地执行多个语句时，可以将语句放在由花括号定义的块中。

- 当你做出双备选决策时，可以使用 if-else 语句。if-else 语句采用以下形式：

```
if(expression)
 statement1;
 else
 statement2;
```

- 正如你可以将多个语句块化，以便在 if 中的表达式为真时全部执行一样，你也可以在 else 之后块化多个语句，以便在计算结果为假时全部执行。

- 你可以在布尔表达式中使用条件 AND 运算符（或简称为 AND 运算符）来确定两个表达式是否都为真。AND 运算符写为两个与号（&&）。

- 你可以使用条件 OR 运算符（或简称为 OR 运算符），当你希望在两个条件中至少有一个为真时发生某个操作。OR 运算符写为 ||。

- 当你在同一个布尔表达式中组合 && 和 || 运算符且没有括号时，&& 运算符优先级更高，这意味着它们的布尔值首先被求值。

- switch 语句将单个变量与一系列精确匹配进行测试。

- 条件运算符用作 if-else 语句的缩写版本。它需要三个由问号和冒号分隔的表达式。

- 你使用 NOT 运算符，它写为感叹号（!），用于否定任何布尔表达式的结果。

- 做出决策时的常见错误包括：使用赋值运算符而非比较运算符、在 if 语句的布尔表达式后插入分号、在应当对一组语句进行块化时未能块化、以及以不正确或低效的方式执行范围检查。

- 在 GUI 应用程序的方法中做出决策，与在控制台应用程序中做出决策没有区别；你可以以相同的方式使用 if、if...else 和 switch 语句。但是，事件驱动程序通常比控制台应用程序需要更少的编码决策，因为某些事件由程序运行时用户的操作决定，而不是由程序员事先编码决定。

## 关键术语

**伪代码** 是一种工具，可帮助程序员通过编写普通英语语句来规划程序的逻辑。

**流程图** 是一种工具，可帮助程序员通过以图表形式编写程序步骤（即一系列由箭头连接的形状）来规划程序的逻辑。

**顺序结构** 是一种程序逻辑单元，其中一个步骤无条件地跟随另一个步骤。

**决策结构** 是一种程序逻辑单元，涉及基于某个值在备选行动方案之间进行选择。

**if 语句** 用于做出单一备选决策。

**块** 是包含在一对花括号内的一个或多个语句的集合。

**控制语句** 是结构中决定随后语句块是否执行的部分。

**K & R 风格** 是一种编写代码的方式，使结构的左花括号与控制语句位于同一行；它以布莱恩·柯尼汉和丹尼斯·里奇命名，他们编写了第一本关于 C 编程语言的书。

**嵌套 if 语句** 是一种一个决策结构包含在另一个决策结构中的语句。

**双备选决策** 有两种可能的结果。

**if-else 语句** 执行双备选决策。

**条件 AND 运算符**（或简称为 **AND 运算符**）确定两个表达式是否都为 **真**；它使用两个与号（&&）编写。

**真值表** 是数学和逻辑中使用的图表，用于根据其各部分的真值来描述整个表达式的真值。

**短路求值** 是 C# 的一项功能，其中 AND 或 OR 表达式的各部分仅被求值到确定整个表达式是 **真** 还是 **假** 所必需的程度为止。

**条件 OR 运算符**（或简称为 **OR 运算符**）确定两个条件中至少有一个是否为 **真**；它使用两个竖线（||）编写。

**布尔逻辑 AND 运算符** 确定两个表达式是否都为 **真**；它使用单个与号（&）编写。与条件 AND 运算符不同，它不使用短路求值。

