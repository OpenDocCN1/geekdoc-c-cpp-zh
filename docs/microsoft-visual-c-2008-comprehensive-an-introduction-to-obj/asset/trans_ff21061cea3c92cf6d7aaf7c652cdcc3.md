

- 通过计算复合条件，您可以执行多个测试，如下所示：

```
for(g = 0; g < 3 && h > 1; ++g)
```

- 您可以在循环执行结束时递减或执行其他任务，如下所示：

```
for(g = 5; g >= 1; --g)
```

- 您可以在循环执行结束时执行多个任务，如下所示：

```
for(g = 0; g < 5; ++g, ++h)
```

- 您可以留空 for 表达式的一个或多个部分，但仍需要两个分号作为占位符来分隔三个部分。

### 两个真相与一个谎言
当您在第 5 章学习数组时，将了解一个类似的循环，即 foreach 循环。

通常，您应该将 for 循环用于其预定用途，即编程确定循环的简写方式。

与决策结构或 while 循环一样，for 循环中的语句可以被组织成语句块。例如，以下循环各显示四次“Hello”和“Goodbye”：

```
const int TIMES = 4;
for(int var = 0; var < TIMES; ++var)
{
    Console.WriteLine("Hello");
    Console.WriteLine("Goodbye");
}
```

如果没有这段代码中的花括号，“Hello”将显示四次，但“Goodbye”只会显示一次。

### 使用 for 循环：两个真相与一个谎言

- 1. 以下语句显示 3 到 6 的数字：
   `for (int x = 3; x <= 6; ++x)`
   `Console.WriteLine(x);`

- 2. 以下语句显示 4 到 9 的数字：
   `for (int x = 3; x < 9; ++x)`
   `Console.WriteLine(x + 1);`

- 3. 以下语句显示 5 到 12 的数字：
   `for (int x = 5; x < 12; ++x)`
   `Console.WriteLine(x);`

*错误的语句是 #2。该循环仅显示 5 到 11 的数字，因为当 x 为 12 时循环体不执行*

## 使用 do 循环

迄今您学习过的每个循环，循环体可能会执行多次，但也可能根本不执行。例如，回顾显示复利的银行余额程序，其部分内容如图 4-10 所示。循环首先测试 response 的值。如果用户未输入 Y，则循环体永远不会执行。while 循环在循环体有机会执行之前，在循环“顶部”检查一个值。

```
Console.Write("Do you want to see your balance? Y or N ...");
inputString = Console.ReadLine();
response = Convert.ToChar(inputString);
while(response == 'Y')
{
    Console.WriteLine("Bank balance is {0}", bankBal.ToString("C"));
    bankBal = bankBal + bankBal * INT_RATE;
    Console.Write("Do you want to see next year's balance? Y or N ...");
    inputString = Console.ReadLine();
    response = Convert.ToChar(inputString);
}
```

图 4-10 使用 while 循环的银行余额程序部分

有时您可能需要循环体至少执行一次。如果是这样，您希望编写一个在第一次迭代后在循环“底部”检查的循环。do 循环在一次重复发生后检查循环底部。图 4-11 显示了 do 循环结构的图示。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_168_0.png)

图 4-11 do 循环流程图

![](img/eb7f478c8faf5839c481ed4df6f56c8b_169_0.png)

```
do
{
    Console.WriteLine("Bank balance is {0}", bankBal.ToString("C"));
    bankBal = bankBal + bankBal * INT_RATE;
    Console.Write("Do you want to see next year's balance? Y or N ...");
    inputString = Console.ReadLine();
    response = Convert.ToChar(inputString);
} while(response == 'Y');
```

> 使用 do 循环时，循环控制变量在循环体执行一次后进行测试。

**图 4-12 使用 do 循环的银行余额程序部分**

图 4-12 显示了银行余额程序中 do 循环的逻辑，以及 C# 代码。循环以关键字 do 开头。循环体紧随其后，并包含在花括号内。在循环内，计算下一个余额并提示用户做出响应。控制循环执行的布尔表达式使用 while 语句编写，放置在循环体之后。bankBal 变量在用户有任何响应选项之前第一次输出。在循环结束时，系统提示用户：“您想查看明年的余额吗？Y 或 N ...” 现在用户可以选择查看更多余额，但第一个余额值是不可避免的。在循环底部检查用户的响应。如果是 Y，则循环重复。

> **注意**
> 在 do 循环中，就风格而言，许多程序员倾向于将 while 表达式与启动循环的 do 关键字对齐。其他人认为，将 while 表达式单独放在一行会增加读者可能将该行误解为其自身 while 语句的开始，而不是 do 语句结束的可能性。

在任何希望循环的情况下，您都不需要使用 do 循环。在银行余额示例中，您可以无条件显示一次银行余额，提示用户，然后启动一个可能不会被进入的 while 循环。但是，当您知道希望某项任务至少执行一次时，do 循环非常方便。

> **提示**
> while 循环是前测试循环——即在循环体执行之前测试循环控制变量的循环。do 循环是后测试循环——即在循环体执行后可测试循环体的循环。

### 使用 do 循环：两个真相与一个谎言

- 1. do 循环在一次重复发生后检查循环底部。
- 2. 控制 do 循环执行的布尔表达式使用 while 语句编写，放置在循环体之后。
- 3. 您永远不需要使用 do 循环，您始终可以用执行一次循环体语句后跟一个 while 循环来替代。

## 使用嵌套循环

正如 if 语句可以嵌套一样，循环语句也可以嵌套。您可以将 while 循环放在 while 循环中，将 for 循环放在 for 循环中，将 while 循环放在 for 循环中，以及任何其他组合。当循环嵌套时，每对循环包含一个内层循环和一个外层循环。内层循环必须完全包含在外层循环内；循环永远不能重叠。图 4-13 显示了一个图示，其中阴影循环嵌套在另一个循环中；阴影区域既是内层循环，也是外层循环的循环体。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_170_0.png)

假设您想以各种利率显示不同年份的未来银行余额。图 4-14 显示了一个应用程序，其中包含由利率控制的外层循环（从图中的第一个阴影语句开始）和由年份控制的内层循环（从第二个阴影语句开始）。该应用程序显示 1000 美元在 4%、6% 和 8% 利率下，为期 1 到 5 年的年复利。图 4-15 显示了输出。

当您在循环中使用循环时，应始终将外层循环视为包含一切的循环。在描述手头任务时，您通常使用“每个”一词来指代内层循环。例如，如果您想为不同的

```
using System;
public class LoopingBankBal2
{
   public static void Main()
   {
      double bankBal;
      double rate;
      int year;
      const double START_BAL = 1000;
      const double START_INT = 0.04;
      const double INT_INCREASE = 0.02;
      const double LAST_INT = 0.08;
      const int END_YEAR = 5;
   for(rate = START_INT; rate <= LAST_INT; rate += INT_INCREASE)
   {
      bankBal = START_BAL;
      Console.WriteLine("Starting bank balance is {0}",
         bankBal.ToString("C"));
      Console.WriteLine(" Interest Rate: {0}",
         rate.ToString("P"));
   for(year = 1; year <= END_YEAR; ++year)
   {
      bankBal = bankBal + bankBal * rate;
      Console.WriteLine(" After year {0}, bank balance is {1}",
         year, bankBal.ToString("C"));
   }
   }
}
```

图 4-14 LoopingBankBal2 程序

