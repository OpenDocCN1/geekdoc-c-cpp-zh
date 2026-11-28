

## 决策制定

### 简要概述

- 决策制定是程序根据程序的不同状态做出选择并执行不同操作的能力。
- if 语句是 C# 中决策制定的基石，可以选择性地包含 else 语句和 else-if 语句，以创建更复杂的行为：

```csharp
if(condition)
{
    // ...
}
else if(another condition)
{
    // ...
}
else
{
    // ...
}
```

- 在 if 语句的条件块中，你可以使用 ==、!=、<、>、<= 和 >= 运算符来检查某事物是否"等于"、"不等于"、"小于"、"大于"、"小于或等于"或"大于或等于"另一侧。
- ! 运算符反转布尔类型。
- 运算符 &&（与运算符）和 ||（或运算符）允许你在 if 语句中检查多个条件。
- if 语句可以嵌套。

任何真正要干活的程序都必须做出决策。这些决策是基于某个特定条件是否为真来做出的。这使得计算机只在满足某些条件或程序处于特定状态时才运行代码段。决策制定的核心是一个名为 if 语句的特殊 C# 语句。我们将先来看看 if 语句，以及几个相关的语句。然后我们将探讨比较两个值的各种方式。接着我们将看几个称为逻辑运算符的其他特殊运算符（听起来没那么可怕，我保证），它们帮助我们创建更复杂的条件。

### 'if' 语句

想象一个简单的场景：一位老师正在给学生打分，想知道根据考试成绩，学生应该得到什么等级。

世界各地的评分系统各不相同，但一个相当典型的系统是发放 A、B、C、D 和 F 等字母等级，其中 A 代表非常高的能力水平，F 代表不及格，而 B、C 和 D 代表介于两者之间的不同水平。

基本流程是老师查看学生的分数，如果分数是 90 分或以上，学生就获得 'A'。如果低于这个分数，但仍在 80 分或以上，则获得 'B'，依此类推，直到不及格。为了确定学生应该获得什么等级，你需要根据某些事情做出决策。我们是*有条件地*做事情——也就是说，这只在某些时候发生。我们只给*部分*学生发 A，而其他人获得 B，还有其他人不及格。

当我们开始讨论决策制定时，让我们一起构建一个程序的过程，该程序将根据学生的分数确定其等级。

让我们从头开始。在 C# 中，决策制定总是从 **if** 语句开始。一个简单的 **if** 语句可以检查两个事物是否相等，如下面的代码所示：

```csharp
if(score == 100)
{
    // Any code between the curly braces gets executed by the program only when
    // the condition in the parentheses is true.
    Console.WriteLine("Perfect score!");
}
```

这应该相当简单直接。一个基本的 **if** 语句由几个部分组成。我们首先使用 **if** 关键字。然后在括号中，我们放入要检查的条件。稍后，我们将讨论一些创建各种条件的额外酷炫且有用的方法。但目前，我们只是使用 == 运算符来检查相等性。然后我们使用花括号（'{' 和 '}'）来显示一个代码块，该代码块仅在条件为真时才运行——在这种情况下，学生的分数是 100。

因此，为了将其放在完整程序的上下文中，以下是这在你的代码中可能的样子：

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace DecisionMaking
{
    class Program
    {
        static void Main(string[] args)
        {
            // Everything up here, before the if-statement will
            // always be executed.

            int score;
            Console.WriteLine("Enter your score: ");
            string scoreAsText = Console.ReadLine();
            score = Convert.ToInt32(scoreAsText);

            if (score == 100)
            {
                // The stuff here inside of the if-statement's code
                // block only gets executed when the condition is met--
                // in this case, if the score is 100.
                Console.WriteLine("Perfect score! You win!");
            }

            // Everything down here, after the if-statement will
            // also always be executed.
            Console.ReadKey();
```

还记得在第 7 章中，我说过“=”运算符不表示等于，就像我们在数学中看到的那样吗？这里看到的相等运算符（“==”）也不表示，尽管它更接近。在数学中，说两个事物相等是一种断言，即两者完全等价，只是以不同形式书写。C# 中的相等运算符略有不同，它是一种检查或查询，用于查看两个事物当前是否具有相同的值。如果是，则比较结果为 true，否则比较结果为 false。

### 'else' 语句

那么，如果你想在一种情况下做一件事，否则做另一件事，该怎么办？例如，如果你想在学生得了 100 分时打印“You win!”，否则打印“You lose!”，该怎么办？这很容易做到，只需在 if 块后立即使用一个 else 块：

```csharp
if(score == 100)
{
    // This code gets executed when the condition is met.
    Console.WriteLine("Perfect score! You win!");
}
else
{
    // This code gets executed when it is not.
    Console.WriteLine("Not a perfect score. You lose.");
}
```

这里需要记住（并加以利用）的是，两个代码块中只有一个会被执行，不会两个都执行。如果执行了一个，就不会执行另一个，但肯定会执行其中一个。

### 'else if' 语句

你也可以更有创意地使用 if 和 else，将许多 if 和 else 串联在一起：

```csharp
if(score == 100)
{
    Console.WriteLine("Perfect score! You win!");
}
else if(score == 99)
{
    Console.WriteLine("Missed it by THAT much."); // Get Smart reference, anyone?
}
else if(score == 0)
{
    Console.WriteLine("You must have been TRYING to get that bad of a score.");
}
else
{
    Console.WriteLine("Ah, come on! That's just boring.");
    Console.WriteLine("Seriously. Next time pick a more interesting score.");
}
```

在此代码中，根据分数，只有一个（且仅一个）块会被执行。

我应该指出，虽然我们迄今所看的大多数 `if` 和 `else` 块中只有一条语句，但这不是要求。你可以在每组花括号内放入任意多的代码。

### 花括号并非总是需要

迄今为止，我们的示例在 `if` 或 `else` 语句后面总是有一个由花括号包围的代码块。如果你正好只有一条语句，那么实际上不需要花括号。因此，我们可以将前面的代码写成这样：

```csharp
if(score == 100)
    Console.WriteLine("Perfect score! You win!");
else if(score == 99)
    Console.WriteLine("Missed it by THAT much."); // Get Smart reference, anyone?
else if(score == 0)
    Console.WriteLine("You must have been TRYING to get that bad of a score.");
else
{
    Console.WriteLine("Ah, come on! That's just boring.");
    Console.WriteLine("Seriously. Next time pick a more interesting score.");
}
```

从最后部分可以看出，如果你有多条语句，则始终需要花括号。

在很多情况下，如果只是单行代码，省略花括号可能更易读，因为花括号往往会给代码增加很多心理负担。所以没有它们，代码感觉更轻盈。

省略花括号时，要记住一个维护问题。存在一种危险：当你稍后对代码进行更改时，可能会意外添加新行并*忘记*添加花括号。这会完全改变代码的执行方式，如下所示：

```csharp
if(score == 100)
    Console.WriteLine("Perfect score! You win!");
    Console.WriteLine("That's awesome!"); // Inadvertently executed every time.
```

请记住，在 C# 中空白字符无关紧要，所以尽管最后那条语句*看起来*属于 `if` 语句，但实际上并不在其中。中间那行仅在条件满足时执行，但最后一行始终会执行，因为它不在 `if` 语句中。

