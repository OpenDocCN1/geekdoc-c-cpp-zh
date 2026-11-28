

创建数组的数组的一种方法是使用以下表示法：

```
int[][] matrix = new int[4][];
matrix[0] = new int[4];
matrix[1] = new int[5];
matrix[2] = new int[2];
matrix[3] = new int[6];

matrix[2][1] = 7;
```

请注意，主数组中的每个数组长度都不同。当然，你也可以让它们长度都相同（稍后我们会看到更好的方法）。当较大数组中的每个数组长度不同时，它被称为交错数组。如果它们长度都相同，通常被称为方形数组或矩形数组。

处理数组的数组还有另一种方法，假设你想要一个矩形数组（这通常是情况）。这被称为多维数组。

要做到这一点，你需要将多个索引放在一组方括号内，如下所示：

```
int[,] matrix = new int[4, 4];
matrix[0, 0] = 1;
matrix[0, 1] = 0;
matrix[3, 3] = 1;
```

值得简要描述一下如何在这些更复杂的数组中查看每个元素。对于数组的数组或交错数组，可能如下所示：

```
int[][] matrix = new int[4][];
matrix[0] = new int[2];
matrix[1] = new int[6];
// Continue filling in values for the jagged array...

for(int row = 0; row < matrix.Length; row++)
{
    for(int column = 0; column < matrix[row].Length; column++)
    {
        Console.Write(matrix[row][column] + " "); // Each item in the row separated by spaces
    }
    Console.WriteLine(); // Rows separated by lines
}
```

或者使用多维数组：

```
int[,] matrix = new int[4,4];
// Fill in contents for multi-dimensional array

// Note: GetLength gives back the size of the multi-dimensional array for a specific index.
for(int row = 0; row < matrix.GetLength(0); row++)
{
    for(int column = 0; column < matrix.GetLength(1); column++)
    {
        Console.Write(matrix[row, column] + " ");
    }
    Console.WriteLine();
}
```

## 'foreach' 循环

为了总结我们对数组的讨论，让我们回到上一章中关于循环的内容。还有一种最终类型的循环，在处理数组时效果非常好。这种循环称为 foreach 循环（即，“为数组中的每个元素执行此特定任务”）。

要使用 foreach 循环，请将 foreach 关键字与数组一起使用，指定循环内要使用的变量名：

```
int[] scores = new int[10];
```

```
foreach (int score in scores)
Console.WriteLine("Someone had this score: " + score);
```

在循环内，你可以使用 score 变量。需要注意的一个关键点是，在循环内，你无法知道自己当前处于哪个索引。（你不知道自己是在 scores[2] 还是 scores[4]。）在许多情况下，这并不是什么大问题。你不关心自己处于哪个索引，你只想对数组中的每个项做些什么。

如果你需要知道自己处于哪个索引，最好改用 for 循环：

```
int[] scores = new int[10];
```

```
for(int index = 0; index < scores.Length; index++)
{
int score = scores[index];
Console.WriteLine("Score #" + index + ": " + score);
}
```

与 for 循环相比，foreach 循环往往更易读。括号内的样板代码较少。此外，在许多情况下，许多 for 循环的第一件事是使用索引从数组中获取正确的项。foreach 循环跳过了这一步。

但是 foreach 循环有些慢，这仅仅是由于其内部机制造成的。如果你发现某个 foreach 循环耗时过长，将其转换为 for 循环是获得额外速度的简单方法。

这留给我们一个最终问题：foreach 循环何时可以使用？简短的答案（目前可能不太容易理解）是，它可以用于任何实现 IEnumerable 接口的对象。我们还没有讨论过接口，但 .NET Framework 中几乎每个容器或集合都使用它。这意味着 foreach 可以用于几乎所有包含多个项的对象。

试一试！

汇总与平均值再探。本章前面，我展示了遍历数组并查找该数组中所有值的总和的代码。我还展示了对数组中的值求平均值的代码。以该代码为起点，将它们重写为使用 foreach 循环。

另外，回答这个问题：为什么不能使用 foreach 循环将一个数组复制到另一个数组，就像我们在上一个“试一试！”部分所做的那样？如果你难以找到答案，不妨尝试编写代码。

## 枚举

### 一句话概括

- 枚举是定义具有特定值的自定义变量类型的一种方式。
- 枚举的定义如下：`public enum DaysOfWeek { Sunday, Monday, Tuesday, Wednesday, Thursday, Friday, Saturday };`
- 枚举通常直接定义在命名空间中，位于任何类或其他类型定义之外。
- 枚举只能采用你明确列出的值，这意味着你不会得到错误或无意义的数据（除非你通过强制转换来强制这样做）。
- 你可以为枚举中的项分配自己的数值：`public enum DaysOfWeek { Sunday = 5, Monday = 6, Tuesday = 7, Wednesday = 8, Thursday = 9, Friday = 10, Saturday = 11 };`

我们进度相当快。每一章都有很多东西要学。不过，本章会稍微轻松一些，因为枚举非常简单易学。

枚举（或枚举类型，简称 enums）是定义自定义变量类型的一种酷炫方式。这是我们将看到的创建自定义类型的多种方式中的第一种。

枚举一词源自 enumerate，意思是“逐个计数”，这基本上就是我们要做的。我们将首先探讨枚举可能有用的各种情况。然后，我们将了解如何创建并使用自己的枚举。在总结本章之前，我们还将了解枚举的几个其他重要特性。

## 枚举基础

让我先举一个枚举可能使用的例子。假设你正在跟踪某个具有已知、小型、特定的可用值集合的事物——例如，一周中的天数。一种方法是在脑海中为每个天数分配数字。星期日是 1，星期一是 2，星期二是 3，依此类推。

因此，你的代码可能如下所示：

```
int dayOfWeek = 3;

if(dayOfWeek == 3)
{
    // Do something here that should only be done on Tuesday.
}
```

为了可读性，你可能决定为每个天数创建一个变量来存储：

```
int sunday = 1;
int monday = 2;
int tuesday = 3;
int wednesday = 4;
int thursday = 5;
int friday = 6;
int saturday = 7;

int dayOfWeek = tuesday;

if(dayOfWeek == tuesday)
{
    // Do something here because it is Tuesday.
}
```

这种情况正是枚举的用途。你创建一个枚举，并列出它可以具有的可能值。

当我们创建枚举时，我们正在定义一种新类型。我们之前讨论过各种类型，但这是我们第一次有机会创建自己的类型。当我们定义新类型时，我们将它们直接放在命名空间中。你使用 enum 关键字，为枚举命名，并在花括号内列出枚举可以具有的值：

```
public enum DaysOfWeek { Sunday, Monday, Tuesday, Wednesday, Thursday, Friday, Saturday };
```

请记住，枚举直接放在命名空间内（位于你可能拥有的其他类或类型之外，包括我们一直在使用的 Program 类）。下面是在上下文中展示的示例：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Enumerations
{
    // You define enumerations directly in the namespace.
    enum DaysOfWeek { Sunday, Monday, Tuesday, Wednesday, Thursday, Friday, Saturday };

    public class Program
    {
        static void Main(string[] args)
        {
```

