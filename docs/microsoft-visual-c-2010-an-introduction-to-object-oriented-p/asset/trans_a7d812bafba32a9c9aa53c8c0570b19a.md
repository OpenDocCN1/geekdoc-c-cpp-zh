

用户输入的数字小于或等于5时，第一个if表达式为假，第二个if表达式永远不会被测试，同样不会产生输出。图4-9显示了程序使用三个不同的输入值执行三次后的输出。请注意，当用户输入的值不在5到10之间时，不会显示任何输出消息；只有当两个if表达式都为真时，才会显示消息。

```
using System;
public class NestedDecision
{
    public static void Main()
    {
        const int HIGH = 10, LOW = 5;
        string numberString;
        int number;
        Console.Write("Enter an integer ");
        numberString = Console.ReadLine();
        number = Convert.ToInt32(numberString);
        if(number > LOW)
        if(number < HIGH)
        Console.WriteLine("{0} is between {1} and {2}",
        number, LOW, HIGH);
    }
}
```

图4-8 使用嵌套if的程序

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_174_0.png)

图4-9 NestedDecision程序三次执行的输出

## 关于等价性比较的说明

程序员在尝试确定等价性时，常常错误地使用单个等号而不是双等号。例如，以下表达式不会将number与HIGH进行比较：

```
number = HIGH
```

相反，它试图将值HIGH赋给变量number。当它作为if语句的一部分时，此赋值是非法的。

赋值运算符作为if语句中测试表达式的一部分而起作用的唯一条件是，赋值是针对布尔变量进行的。例如，假设一个工资单程序包含名为doesEmployeeHaveDependents的布尔变量，然后使用以下语句：

```
if(doesEmployeeHaveDependents = numDependents > 0)...
```

在这种情况下，numDependents将与0进行比较，结果（true或false）将被赋给doesEmployeeHaveDependents。然后将根据结果做出决定。

## 使用if语句进行决策

- 1. 在C#中，必须将if语句的求值表达式放在括号内。
- 2. 在C#中，要使多个语句依赖于if，它们必须缩进。
- 3. 在C#中，可以将一个if语句放在依赖于另一个if语句的块中。

错误的陈述是#2。仅靠缩进不会导致多个语句依赖于if；要使多个语句依赖于if，它们必须用大括号括起来。

## 使用if-else语句进行决策

你做出的一些决策是双重选择决策；它们有两种可能的结果操作。如果你希望在布尔表达式求值为真时执行一个操作，在求值为假时执行另一个操作，可以使用if-else语句。if-else语句采用以下形式：

```
if(expression)
statement1;
else
statement2;
```

正如你可以将多个语句阻塞，以便当if中的表达式为真时它们都执行一样，你也可以在else后阻塞多个语句，以便当求值表达式为假时它们都执行。

例如，图4-10显示了if-else语句的逻辑，图4-11显示了包含该语句的程序。每次执行程序时，两个WriteLine()语句中的一个会执行。图4-12显示了程序的两次执行。

你可以编写没有else的if，但编写没有if的else是非法的。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_176_0.png)

图4-10 显示双重选择if-else语句逻辑的流程图和代码

```
using System;
public class IfElseDecision
{
    public static void Main()
    {
        const int HIGH = 10;
        string numberString;
        int number;
        Console.Write("Enter an integer ");
        numberString = Console.ReadLine();
        number = Convert.ToInt32(numberString);
        if(number > HIGH)
            Console.WriteLine("{0} is greater than {1}",
            number, HIGH);
        else
            Console.WriteLine("{0} is not greater than {1}",
            number, HIGH);
    }
}
```

图4-11中if-else示例所示的缩进不是必需的，但是标准做法。你将关键字if与关键字else垂直对齐，然后缩进依赖于求值的操作语句。

图4-11 带有双重选择if-else语句的程序

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_177_0.png)

图4-12 IfElseDecision程序两次执行的输出

当if-else语句嵌套时，每个else总是与最近的未配对if配对。例如，在以下代码中，else与第二个if配对。

```
if(saleAmount > 1000)
    if(saleAmount < 2000)
        bonus = 100;
    else
        bonus = 50;
```

在此示例中，分配了以下奖金：

- 如果saleAmount在$1000和$2000之间，bonus为$100，因为两个求值表达式都为真。
- 如果saleAmount为$2000或更多，bonus为$50，因为第一个求值表达式为真，第二个为假。
- 如果saleAmount为$1000或更少，bonus未分配，因为第一个求值表达式为假且没有相应的else。

## 使用if-else语句进行决策

- 1. 双重选择决策有两种可能的结果。
- 2. 在if-else语句中，分号始终是在else之前键入的最后一个字符。
- 3. 当if-else语句嵌套时，第一个if总是与第一个else配对。

## 在if语句中使用复合表达式

在你遇到的许多编程场景中，在采取行动之前需要做出多个决策。例如，假设有一项特定的大学奖学金可用：

- 如果你的高中班级排名高于75百分位
- 并且如果你的平均绩点高于3.0
- 并且如果你是本州居民
- 或者如果你是合作州的居民
- 或者如果你参加过至少五项课外活动并担任过兼职工作

无论需要做出多少决策，你都可以通过使用一系列if语句来测试相应变量，从而决定任何学生的奖学金资格。但是，为了方便和清晰，你可以使用条件AND和OR运算符的组合将多个决策合并到单个if语句中，以创建复合布尔表达式。

## 使用条件AND运算符

作为嵌套if语句的替代方案，你可以使用条件AND运算符（或简称为AND运算符）来创建复合布尔表达式。条件AND运算符写为两个与号（&&）。

一个可以帮助你理解&&运算符的工具是真值表。真值表是数学和逻辑中用于根据其各部分的真假来描述整个表达式真假的图表。表4-1显示了一个真值表，列出了复合布尔表达式的所有可能性。对于任何两个表达式x和y，表达式x && y只有在x和y各自都为真时才为真。如果x或y中任何一个为假，或者两者都为假，那么表达式x && y为假。

| x | y | x && y |
|---|---|---|
| 真 | 真 | 真 |
| 真 | 假 | 假 |
| 假 | 真 | 假 |
| 假 | 假 | 假 |

表4-1 条件&&运算符的真值表

例如，图4-13中显示的两个代码示例的工作方式完全相同。对age变量进行测试，如果它大于或等于0且小于120，则会显示一条消息来说明该值有效。

```
// using &&
if(age >= 0 && age < 120)
Console.WriteLine("Age is valid");
// using nested ifs
if(age >= 0)
if(age < 120)
Console.WriteLine("Age is valid");
```

图4-13 &&运算符与嵌套if语句的比较

使用&&运算符从来不是必需的，因为嵌套if语句可以达到相同的结果，但使用&&运算符通常可以使你的代码更简洁、更不易出错、更易于理解。

