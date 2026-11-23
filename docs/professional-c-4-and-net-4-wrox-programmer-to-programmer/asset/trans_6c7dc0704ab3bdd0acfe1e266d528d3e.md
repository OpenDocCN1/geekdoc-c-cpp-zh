

如果要在任一条件下执行多条语句，则需要使用花括号（{ }）将这些语句合并在一起形成一个块。（这也适用于其他可以将语句合并为块的 C# 构造，例如 for 和 while 循环）：

```csharp
bool isZero;
if (i == 0)
{
    isZero = true;
    Console.WriteLine("i is Zero");
}
else
{
    isZero = false;
    Console.WriteLine("i is Non-zero");
}
```

如果需要，可以使用没有最终 else 语句的 if 语句。还可以组合 else if 子句来测试多个条件：

```csharp
using System;

namespace Wrox
{
    class MainEntryPoint
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Type in a string");
            string input;
            input = Console.ReadLine();
            if (input == "")
            {
                Console.WriteLine("You typed in an empty string.");
            }
            else if (input.Length < 5)
            {
                Console.WriteLine("The string had less than 5 characters.");
            }
            else if (input.Length < 10)
            {
                Console.WriteLine("The string had at least 5 but less than 10 Characters.");
            }
            Console.WriteLine("The string was " + input);
        }
    }
}
```

可以向 if 子句添加的 else if 数量没有限制。

你会注意到，前面的示例声明了一个名为 input 的字符串变量，让用户在命令行中输入文本，将其输入到 input 中，然后测试这个字符串变量的长度。代码还展示了在 C# 中字符串操作是多么简单。例如，要查找 input 的长度，请使用 input.Length。

关于 if 有一点需要注意的是，如果条件分支中只有一条语句，则不需要使用花括号：

```csharp
if (i == 0)   // Let's add some brackets here.
    Console.WriteLine("i is Zero");   // This will only execute if i == 0
Console.WriteLine("I can be anything");   // Will execute whatever the
                                          // value of i
```

然而，为了保持一致性，许多程序员在使用 if 语句时都倾向于使用花括号。

这里介绍的 if 语句还说明了一些会产生值的 C# 运算符。特别是，C# 使用 == 来比较变量是否相等。不要为此目的使用 =。单个 = 用于赋值。

在 C# 中，if 子句中的表达式必须求值为布尔值。无法直接测试整数（例如从函数返回的整数）。必须将返回的整数转换为布尔值 true 或 false，例如，通过将值与零或 null 进行比较：

```csharp
if (DoSomething() == 0)
{
    // Non-zero value returned
}
else
{
    // Returned zero
}
```

## switch 语句

switch 语句适用于从一组互斥的分支中选择一个执行分支。它的形式是一个 switch 参数，后跟一系列 case 子句。当 switch 参数中的表达式求值为某个 case 子句旁的值时，紧随该 case 子句之后的代码将执行。这是一个不需要使用花括号将语句合并为块的示例；相反，你使用 break 语句来标记每个 case 的代码结束。你还可以在 switch 语句中包含一个 default case，如果表达式未求值为任何其他 case，则会执行该 default case。以下 switch 语句测试 integerA 变量的值：

```csharp
switch (integerA)
{
    case 1:
        Console.WriteLine("integerA =1");
        break;
    case 2:
        Console.WriteLine("integerA =2");
        break;
    case 3:
        Console.WriteLine("integerA =3");
        break;
    default:
        Console.WriteLine("integerA is not 1, 2, or 3");
        break;
}
```

请注意，case 值必须是常量表达式；不允许使用变量。

虽然 C 和 C++ 程序员应该对 switch 语句很熟悉，但 C# 的 switch case 比其 C++ 等价物更安全一些。具体来说，它在几乎所有情况下都禁止 fall-through 条件。这意味着，如果块中较早触发了某个 case 子句，除非使用 goto 语句标记你也希望触发后续子句，否则后续子句无法触发。编译器通过将每个未配备 break 语句的 case 子句标记为类似于以下内容的错误来强制执行此限制：

> 控制不能从一个 case 标签（"case 2:"）落入另一个 case 标签

诚然，fall-through 行为在有限数量的情况下是可取的，但在绝大多数情况下，它是非预期的，并会导致难以发现的逻辑错误。为常规情况编写代码，而不是为例外情况编写代码，难道不是更好吗？

不过，通过灵活使用 goto 语句，你可以在 switch case 中复制 fall-through 功能。但是，如果你真的很想这样做，可能应该重新考虑你的方法。

以下代码既说明了如何使用 goto 来模拟 fall-through，也说明了生成的代码可能有多混乱：

```csharp
// assume country and language are of type string
switch(country)
{
    case "America":
        CallAmericanOnlyMethod();
        goto case "Britain";
    case "France":
        Language = "French";
        goto case "Britain";
    case "Britain":
        Language = "English";
        break;
}
```

不过，不允许 fall-through 规则有一个例外：如果某个 case 为空，则可以从一个 case 落入下一个 case。这允许你以相同的方式处理两个或多个 case（无需使用 goto 语句）：

```csharp
switch(country)
{
    case "au":
    case "uk":
    case "us":
        Language = "English";
        break;
    case "de":
        Language = "German";
        break;
}
```

关于 C# 中 switch 语句的一个有趣点是，case 的顺序无关紧要——你甚至可以把 default case 放在第一位！因此，不能有两个相同的 case。这包括值相同的不同常量，因此例如你不能这样做：

```csharp
// assume country is of type string
const string england = "uk";
const string britain = "uk";
switch(country)
{
    case england:
    case britain:    // This will cause a compilation error.
        language = "English";
        break;
}
```

前面的代码还展示了 C# 中 switch 语句与 C++ 的另一个不同之处：在 C# 中，允许使用字符串作为被测试的变量。

## 循环

C# 提供了四种不同的循环（for、while、do ... while 和 foreach），允许你重复执行一段代码，直到满足某个条件为止。

### for 循环

C# for 循环提供了一种在执行下一次迭代之前测试特定条件是否成立的循环遍历机制。语法是：

```csharp
for (initializer; condition; iterator)
    Statement(s)
```

- 初始化器是在第一次执行循环之前求值的表达式（通常用于初始化作为循环计数器的局部变量）。
- 条件是在每次新循环迭代之前检查的表达式（必须求值为 true 才能执行下一次迭代）。
- 迭代器是在每次迭代后求值的表达式（通常用于递增循环计数器）。

当条件求值为 false 时，迭代结束。

for 循环被称为前测试循环，因为循环条件在执行循环语句之前求值，因此如果循环条件为 false，循环内容根本不会执行。

for 循环非常适合重复执行一条语句或一组语句预定的次数。以下示例是 for 循环的典型用法。以下代码将输出 0 到 99 的所有整数：

```csharp
for (int i = 0; i < 100; i=i+1) // This is equivalent to
{ // For i = 0 to 99 in VB.
    Console.WriteLine(i);
}
```

在这里，你声明一个名为 i 的 int 并将其初始化为零。这将用作循环计数器。然后立即测试它是否小于 100。因为此条件求值为 true，所以执行循环中的代码，显示值 0。然后将计数器加一，再次执行此过程。当 i 达到 100 时，循环结束。

实际上，前面循环的写法并不完全是你通常会采用的写法。C# 有为变量加 1 的简写形式，因此你可以简单地写 i++，而不是 i = i + 1：

```csharp
for (int i = 0; i < 100; i++)
{
    // etc.
}
```

你还可以在前面的示例中为迭代变量 i 使用类型推断。使用类型推断时，循环结构如下：

```csharp
for (var i = 0; i < 100; i++)
...
```

嵌套 for 循环并不罕见，这样内层循环会为外层循环的每次迭代完整执行一次。这种方案通常用于遍历矩形多维数组中的每个元素。最外层循环遍历每一行，内层循环遍历特定行中的每一列。以下代码显示数字行。它还使用了另一个 Console 方法 Console.Write()，其作用与 Console.WriteLine() 相同，但不会向输出发送回车符。

```csharp
using System;

namespace Wrox
{
    class MainEntryPoint
    {
        static void Main(string[] args)
        {
            // This loop iterates through rows
            for (int i = 0; i < 100; i+=10)
            {
                // This loop iterates through columns
                for (int j = i; j < i + 10; j++)
```

