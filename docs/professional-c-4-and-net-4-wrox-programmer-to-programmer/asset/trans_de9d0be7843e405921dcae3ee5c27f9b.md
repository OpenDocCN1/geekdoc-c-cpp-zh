
{
    Console.Write(" * " + j);
}
Console.WriteLine();
}
}
}
}
```

代码片段 NestedFor.cs

虽然 j 是整数，但它会自动转换为字符串，以便进行串联。

前面的示例产生以下输出：

```
0 1 2 3 4 5 6 7 8 9
10 11 12 13 14 15 16 17 18 19
20 21 22 23 24 25 26 27 28 29
30 31 32 33 34 35 36 37 38 39
40 41 42 43 44 45 46 47 48 49
50 51 52 53 54 55 56 57 58 59
60 61 62 63 64 65 66 67 68 69
70 71 72 73 74 75 76 77 78 79
80 81 82 83 84 85 86 87 88 89
90 91 92 93 94 95 96 97 98 99
```

虽然在 for 循环的测试条件中计算非计数器变量的内容在技术上是可能的，但这绝非典型做法。同样，也可以省略 for 循环中的一个（甚至全部）表达式。然而，在这种情况下，你应该考虑使用 while 循环。

## while 循环

与 for 循环类似，while 是前测试循环。语法相似，但 while 循环只接受一个表达式：

```
while(condition)
statement();
```

与 for 循环不同，while 循环最常用于重复执行一条语句或一组语句，其循环次数在循环开始前是未知的。通常，while 循环体内的某条语句会在某次迭代时将布尔标志设置为 false，从而触发循环结束，如下示例所示：

```
bool condition = false;
while (condition)
{
    // This loop spins until the condition is true.
    DoSomething();
    condition = CheckCondition(); // assume CheckCondition() returns a bool
}
```

## do...while 循环

do...while 循环是 while 循环的后测试版本。这意味着循环的测试条件在循环体执行后才会求值。因此，do...while 循环适用于必须至少执行一次语句块的情况，如本示例所示：

```
bool condition;
do
{
    // This loop will at least execute once, even if Condition is false.
    MustBeCalledAtLeastOnce();
    condition = CheckCondition();
} while (condition);
```

## foreach 循环

foreach 循环允许你遍历集合中的每个项目。目前，我们不必过分关注集合究竟是什么（在第 10 章“集合”中会有详细说明）；我们只需说它是表示对象列表的对象。从技术角度讲，要被视为集合，它必须支持名为 `IEnumerable` 的接口。集合的示例包括 `C#` 数组、`System.Collection` 命名空间中的集合类以及用户定义的集合类。如果假设 `arrayOfInts` 是（不出所料）一个 int 数组，你可以从以下代码中了解 `foreach` 的语法：

```
foreach (int temp in arrayOfInts)
{
    Console.WriteLine(temp);
}
```

在这里，foreach 逐个元素地遍历数组。对于每个元素，它将元素的值放入名为 temp 的 int 变量中，然后执行一次循环迭代。

这是另一个可以使用类型推断的情况。foreach 循环将变为：

```
foreach (var temp in arrayOfInts)
...
```

temp 将被推断为 int，因为这是集合项的类型。

使用 foreach 时需要注意的一个重要点是，你不能更改集合中项的值（前面代码中的 temp），因此以下代码无法编译：

```
foreach (int temp in arrayOfInts)
{
    temp++;
    Console.WriteLine(temp);
}
```

如果你需要遍历集合中的项并更改它们的值，则需要改用 for 循环。

## 跳转语句

C# 提供了一些语句，允许你立即跳转到程序中的另一行。其中第一个，当然，就是臭名昭著的 goto 语句。

### goto 语句

goto 语句允许你直接跳转到程序中另一行指定的位置，该位置由标签指示（这只是一个后跟冒号的标识符）：

```
goto Label;
Console.WriteLine("This won't be executed");
Label:
Console.WriteLine("Continuing execution from here");
```

goto 语句涉及许多限制。你不能跳转到 for 循环等代码块中，不能跳出类，也不能在 try...catch 块之后退出 finally 块（第 15 章“错误和异常”将探讨使用 try...catch finally 进行异常处理）。

goto 语句的名声可能早已传开，在大多数情况下，其使用都受到严厉反对。总的来说，它当然不符合良好的面向对象编程实践。

### break 语句

你之前已经简要接触过 break 语句——即在 switch 语句中用于退出某个 case 时使用。实际上，break 也可用于退出 for、foreach、while 或 do...while 循环。控制权将转移到循环结束后的紧随其后的语句。如果该语句出现在嵌套循环中，控制权将转移到最内层循环的末尾。如果 break 出现在 switch 语句或循环之外，将发生编译时错误。

### continue 语句

continue 语句与 break 类似，也必须在 for、foreach、while 或 do...while 循环内使用。但是，它仅退出循环的当前迭代，这意味着执行将从下一次循环迭代的开头重新开始，而不是完全退出循环。

### return 语句

return 语句用于退出类的方法，并将控制权返回给方法的调用者。如果方法有返回类型，return 必须返回该类型的值；否则，如果方法返回 void，则应使用不带表达式的 return。

## 枚举

枚举是一种用户定义的整数类型。当你声明枚举时，会指定该枚举的实例可以包含的一组可接受值。不仅如此，你还可以为这些值提供用户友好的名称。如果在代码中尝试将不在可接受值集合中的值赋给该枚举的实例，编译器会报错。

创建枚举从长远来看可以为你节省大量时间和麻烦。使用枚举而非普通整数至少有三个好处：

- 如前所述，枚举有助于确保变量仅被赋予合法且预期的值，从而使代码更易于维护。
- 枚举允许你使用描述性名称而非晦涩的“魔法”数字来引用整数值，从而使代码更清晰。
- 枚举还能让代码更易于输入。当你要为枚举类型的实例赋值时，Visual Studio .NET IDE 将通过 IntelliSense 弹出一个可接受值的列表框，以节省按键并提醒你可能的选项。

可以按以下方式定义枚举：

```
public enum TimeOfDay
{
    Morning = 0,
    Afternoon = 1,
    Evening = 2
}
```

在这种情况下，你使用整数值来表示枚举中一天中的每个时段。现在可以将这些值作为枚举的成员来访问。例如，TimeOfDay.Morning 将返回值 0。你通常会使用此枚举将适当的值传递给方法，并在 switch 语句中遍历可能的值：

```
class EnumExample
{
    public static int Main()
    {
        WriteGreeting(TimeOfDay.Morning);
        return 0;
    }

    static void WriteGreeting(TimeOfDay timeOfDay)
    {
        switch(timeOfDay)
        {
            case TimeOfDay.Morning:
                Console.WriteLine("Good morning!");
                break;
            case TimeOfDay.Afternoon:
                Console.WriteLine("Good afternoon!");
                break;
            case TimeOfDay.Evening:
                Console.WriteLine("Good evening!");
                break;
            default:
                Console.WriteLine("Hello!");
                break;
        }
    }
}
```

C# 中枚举的真正威力在于，它们在幕后被实例化为派生自基类 System.Enum 的结构。这意味着可以对它们调用方法来执行一些有用的任务。请注意，由于 .NET Framework 的实现方式，将枚举在语法上视为结构不会带来性能损失。在实践中，代码编译后，枚举将作为原始类型存在，就像 int 和 float 一样。

可以使用前面的 TimeOfDay 枚举，如下示例所示获取枚举的字符串表示形式：

```
TimeOfDay time = TimeOfDay.Afternoon;
Console.WriteLine(time.ToString());
```

这将返回字符串 "Afternoon"。

或者，你可以从字符串获取枚举值：

```
TimeOfDay time = (TimeOfDay) Enum.Parse(typeof(TimeOfDay), "afternoon", true);
Console.WriteLine((int)time);
```

此代码片段既说明了如何从字符串获取枚举值，也说明了如何将其转换为整数。要从字符串转换，需要使用静态 Enum.Parse() 方法，如所示，它接受三个参数。第一个是要考虑的枚举类型。语法是关键字 typeof 后跟括号中的枚举类名称。（第 7 章将更详细地探讨 typeof 运算符。）第二个参数是要转换的字符串，第三个参数是一个 bool，指示转换时是否忽略大小写。最后，请注意 Enum.Parse() 实际上返回一个对象引用——你需要将其显式转换为所需的枚举类型（这是一个拆箱操作示例）。对于前面的代码，这将作为对象返回值 1，对应于枚举值 TimeOfDay.Afternoon。显式转换为 int 后，这再次生成值 1。

System.Enum 上的其他方法可以执行诸如返回枚举定义中的值数量或列出值名称等操作。完整详情请参阅 MSDN 文档。

## 命名空间

如前所述，命名空间提供了一种组织相关类和其他类型的方法。与文件或组件不同，命名空间是逻辑分组而非物理分组。当你在 C# 文件中定义类时，可以将其包含在命名空间定义中。稍后，当你在另一个文件中定义执行相关工作的另一个类时，可以将其包含在同一命名空间中，从而创建逻辑分组，向使用这些类的其他开发人员指示它们之间的关系和用法：

```
namespace CustomerPhoneBookApp
{
    using System;

    public struct Subscriber
```
