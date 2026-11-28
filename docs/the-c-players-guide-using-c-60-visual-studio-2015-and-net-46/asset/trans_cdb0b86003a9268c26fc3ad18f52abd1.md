

else
{
    Console.WriteLine("You still have shields left. The world is safe.");
}

这也不一定非得到此为止。你可以把 if 语句嵌套在 if 语句里，再嵌套在 if 语句里，甚至嵌套更多 if 语句。不过，能做到并不代表就是好主意。嵌套过多会导致代码可读性降低。在有需要时（而且总会有需要）可以使用，但不要过度使用。

**试一试！**

正数还是负数？许多人容易遇到的一个问题是，在涉及负数时进行乘法运算。他们通常在试图判断结果应该是正数还是负数时遇到麻烦。

你将编写一个程序来帮助他们！但有个条件。在这个示例中，你被禁止实际进行乘法运算来得出答案。（直接取两个数相乘，然后检查结果是大于还是小于零，这太容易了。）相反，你将遵循人类必须遵循的相同逻辑来得出答案。

当你将两个数相乘时，如果这两个数的符号相同（都为正或都为负），结果为正数。如果它们符号不同，结果为负数。

编写一个程序，提示用户输入两个数字，然后使用上述规则，打印出结果应该是正数还是负数。

## 条件运算符 ?:

现在我们对逻辑有了一些了解，我想介绍 C# 中的另一个运算符。还记得我们在第 7 章首次讨论运算符时，如何讨论一元运算符和二元运算符吗？一元运算符只作用于一个对象（例如负号），而二元运算符作用于两个对象（加法或减法）。我将介绍一个新运算符，它是一个三元运算符。这意味着它作用于三个部分。这对你来说可能有点奇怪。它确实应该如此。在数学或编程中看到这种东西并不常见（尽管这个特定的运算符在许多语言中都有）。

这个运算符称为条件运算符，其工作方式很像 if-else 语句。它使用 ? 和 : 字符，如下所示：

```
(boolean condition) ? value if true : value if false
```

在实际示例中，它可能如下所示：

```
Console.WriteLine((score > 70) ? "You passed!" : "You failed.");
```

使用条件运算符能做的一切，原本也可以不使用它来完成。但它是一种不错的简写方式，能让代码变得非常易读。另一方面，它也可能降低可读性，因此并不总是更好的选择。这只是一个你可能会觉得有用的替代方案。

## switch 语句

### 简要概述

- switch 语句是 if 语句的一种替代方案，尤其是当涉及大量“else if ... else if ... else if ...”这类结构时。
- 在 switch 语句中可以使用以下类型：bool、string 和所有整型。
- 也可以使用枚举。（参见第 13 章。）
- 与 C++ 和 Java 不同，没有隐式贯穿，这意味着你不能省略 break 语句，从而允许代码从一个 case 块进入下一个，例外情况是将多个 case 标签放在一起（它们之间没有任何代码）。

在上一章中，我们学习了基本的 if 语句和决策。在进入下一个主题之前，我们想花点时间讨论一下 C# 中与 if 语句非常相似的一种语句。这些语句称为 switch 语句。在这里，可以把 switch 想象成铁路道岔，它决定火车最终会行驶在哪条轨道上。

我们将探讨何时使用 switch 语句、如何使用它们，最后再介绍关于 switch 语句的几个额外细节。

用 switch 语句能做的任何事情，也都可以用 if 语句完成。（理论上，如果你愿意，可以跳过整章，但你最终会在“现实世界”中遇到 switch 语句，了解它们是什么会很有帮助。）

我应该指出，虽然使用 switch 与 if-else 之间可能存在一些微小的性能权衡（通常认为 switch 速度一样快或更快，具体取决于情况），但这通常不足以压倒可读性问题。通常来说，为你自己着想，应该选择可读性最好的那个版本。

### switch 语句基础

有一个变量，并根据该变量的值执行不同操作，这种情况很常见。例如，假设我们有一个包含五个选项（1-5）的菜单。用户输入他们的选择，我们将其存储在一个变量中。我们希望根据他们选择的值执行不同的操作。

仅使用我们已知的工具，我们可能会想到一个复杂的 if-else 语句。或者更确切地说，是一个 if/else-if/else-if/else-if/else-if/else 语句。类似这样：

```
int menuChoice = 3;

if (menuChoice == 1)
{
    Console.WriteLine("You chose option #1.");
}
else if (menuChoice == 2)
{
    Console.WriteLine("You chose option #2. I like that one too!");
}
else if (menuChoice == 3)
{
    Console.WriteLine("I can't believe you chose option #3.");
}
else if (menuChoice == 4)
{
    Console.WriteLine("You can do better than 4....");
}
else if (menuChoice == 5)
{
    Console.WriteLine("5? Really? That's what you went with?");
}
else
{
    Console.WriteLine("Hey! That wasn't even an option!");
}
```

这样可以完成任务，但也可以使用 switch 语句来实现。

要创建 switch 语句，我们将使用 switch 关键字，并为每个“情况”或选项使用 case 关键字。我们还将使用 break 和 default 关键字，但我们稍后会详细讨论它们。上面的 if 语句作为 switch 语句将如下所示：

```
int menuChoice = 3;

switch (menuChoice)
{
    case 1:
        Console.WriteLine("You chose option #1");
        break;
    case 2:
        Console.WriteLine("You chose option #2. I like that one too!");
        break;
    case 3:
        Console.WriteLine("I can't believe you chose option #3.");
        break;
    case 4:
        Console.WriteLine("You can do better than 4....");
        break;
    case 5:
        Console.WriteLine("5? Really? That's what you went with?");
        break;
    default:
        Console.WriteLine("Hey! That wasn't even an option!");
        break;
}
```

如你所见，我们以 **switch** 语句开始，并在括号中放置我们要基于其进行“切换”的变量。

然后，我们有一系列 **case** 语句（有时称为 **case** 标签），它们表示如果变量与 **case** 语句的值匹配，则包含的代码块将是执行流程所去的位置。

需要注意的是，执行流程将进入恰好一个 **case** 标签，因此你永远不会出现多个 **case** 块被执行的情况。

在每个 **case** 块的末尾，你必须放置 **break** 关键字，它将执行流程发送回整个 **switch** 语句之外，并继续执行代码的下一部分。

此外，我们可以有一个 **default** 标签，它指示如果没有其他 case 标签匹配，执行流程应该去哪里。**default** 标签*不需要*是最后一个，但通常人们会把它放在那里，并且这样做是良好的实践。**default** 块充当一种兜底机制，用于处理除其他 **case** 标签的特定情况之外的任何内容。请注意，这类似于我们原始的巨型 **if** 语句中的最后一个 **else** 块。

### switch 语句允许的类型

在上面的示例中，我们可以看到可以在 **switch** 语句中使用 **int** 类型。并非所有类型都可以在 **switch** 中使用，但许多可以。可以使用的类型列表如下：**bool**、**string** 和任何整型（包括 **char**）。

我们也可以在 switch 语句中使用枚举，尽管我们还没有讨论过它们。我们将在稍后的第 14 章中讨论。

### 没有隐式贯穿

如果你是从 C++ 或 Java 世界进入 C# 世界，你可能知道一个小技巧：如果省略 **break** 语句，一个 case 块可以“贯穿”到下一个块。

例如，你可以在 C++ 和 Java 中这样做：

```
// This doesn't work in C#
// switch (menuChoice)
// {
//     case 1:
//         Console.WriteLine("You chose 1.");
//     case 2:
//         Console.WriteLine("You chose 2. Or maybe you chose 1.");
//         break;
// }
```

