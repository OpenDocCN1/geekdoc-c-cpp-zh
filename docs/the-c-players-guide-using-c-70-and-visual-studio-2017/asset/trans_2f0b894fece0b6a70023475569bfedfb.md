

## switch 语句

- **简而言之**
  - switch 语句是 `if` 语句的替代方案，尤其当涉及大量“else if X... else if Y... else if Z...”这类内容时。
  - 在 switch 语句中，你还可以使用以下类型：`bool`、`string` 以及所有整数类型。
  - 你还可以使用枚举（第 14 章）。
  - 你不能从一个 case 块贯穿（fall through）到另一个 case 块。你总需要在块的末尾加上 `break`（或 `return`）。

在上一章中，我们看了基本的 `if` 语句和决策。C# 还有另一种与 `if` 语句非常相似的语句。这些语句被称为 `switch` 语句。在这种情况下，可以把 switch 想象成铁路的道岔，它决定火车将行驶在哪条轨道上。

我们将看看什么时候会想使用 `switch` 语句、如何使用它们，最后再用一些关于 `switch` 语句的额外细节来收尾。

用 `switch` 语句能做的任何事情，用 `if` 语句也都能做到。虽然使用 `switch` 与 if-else 相比可能存在一些微小的性能取舍（视情况而定，`switch` 通常被认为一样快甚至更快），但这通常不足以盖过可读性方面的考虑。通常最好选择能产出最易读代码的那个版本。

### switch 语句基础

有一个变量，并且想根据它的值做不同的事情，这是很常见的。例如，假设我们有一个包含五个选项（1-5）的菜单。用户输入他们的选择，我们把它存进一个变量。我们想根据他们选择的值做不同的事情。

只用我们已经知道的工具，我们大概会想到一个复杂的 `if-else` 语句。或者更准确地说，是一个 `if/else-if/else-if/else-if/else` 语句。类似这样：

```
int menuChoice = 3;
if (menuChoice == 1)
    Console.WriteLine("You chose option #1.");
else if (menuChoice == 2)
    Console.WriteLine("You chose option #2. I like that one too!");
else if (menuChoice == 3)
    Console.WriteLine("I can't believe you chose option #3.");
else if (menuChoice == 4)
    Console.WriteLine("You can do better than 4....");
else if (menuChoice == 5)
    Console.WriteLine("5? Really? That's what you went with?");
else
    Console.WriteLine("Hey! That wasn't even an option!");
```

这样能完成任务，但也可以用 **switch** 语句来实现。

要构造一个等价的 **switch** 语句，我们会使用 **switch** 关键字，并为每一个各种“情况”或选项使用一个 **case** 关键字。我们还会用到 **break** 和 **default** 关键字，但稍后我们会更详细地讨论它们。上面那个 **if** 语句写成 **switch** 语句会是这样：

```
int menuChoice = 3;
switch (menuChoice)
{
    case 1:
        Console.WriteLine("You chose option #1");
        break;
    case 2:
        Console.WriteLine("You chose option #2. I like that one too");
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

如你所见，我们从 **switch** 语句开始，在括号中放入我们要作为“switch”依据的变量。

然后是一系列 **case** 语句（有时称为 **case** 标签），它们表示如果变量与 **case** 语句中的值匹配，执行流就会进入后面的代码块。重要的是要注意，执行流只会进入恰好一个 **case** 标签，所以你绝不会遇到多个 **case** 块被执行的情况。

在每个 **case** 块的末尾，你必须放上 **break** 关键字，它会让执行流回到整个 **switch** 语句之外，继续往下到代码的下一部分。

我们还可以有一个 **default** 标签，它表示如果没有任何其他 case 标签匹配，执行流应该去哪里。**default** 标签*不*必须是最后一个，但这样做是典型且良好的实践。**default** 块起到一种兜底的作用，处理除其他 **case** 标签所针对的特定情况之外的一切。注意，这就像我们最初那个巨大的 **if** 语句中的最后一个 **else** 块。

switch 语句不允许在 case 条件中使用任意逻辑。也就是说，用 **if** 语句，我们可以写类似 **if(x < 10)** 的东西，而 switch 语句没有对应的写法。你不能写 **case < 10:** 或 **case x < 10:**。如果你想要任意逻辑，那就只能退回到 **if** 语句。

### switch 语句允许的类型

在上面的例子中，我们看到可以在 **switch** 语句中使用 **int** 类型。并非所有类型都能用在 **switch** 中，但很多可以。可以使用的类型列表如下：**bool、string**，以及任何整数类型（包括 **char**）。我们还没有讨论枚举（第 14 章），但枚举也可以用在 **switch** 语句中。

### 不允许隐式贯穿

C++ 和 Java 有个小技巧：如果你省略 **break** 语句，就可以让一个 **case** 块“贯穿”到下一个 **case** 块。但在 C# 中这是被禁止的：

```
switch (menuChoice) // This DOES NOT work in C#
{
 case 1:
 Console.WriteLine("You chose 1.");
 case 2:
 Console.WriteLine("You chose 2. Or maybe you chose 1.");
 break;
}
```

因为 **case 1** 块中没有 **break**，那里的代码会被执行，然后继续往下进入 **case 2** 块。这在 C# 中是不允许的。每个 **case** 块都需要一个 **break** 语句。

要求这样做的原因是，人们*意外地*这么做的次数远远多于有意这么做。他们不小心漏掉了 **break** 语句，导致一个通常很难排查的 bug。为了防止这种情况，C# 不允许你跳过 **break** 语句并贯穿下去。

不过，有一种情况你*可以*这么做：多个 case 块之间没有任何代码：

```
switch (menuChoice) // This DOES work in C#
{
 case 1:
 case 2:
 Console.WriteLine("You chose option 1 or 2.");
 break;
}
```

在这种情况下，1 和 2 最终都进入同一个 case 块。虽然 **case 1** 没有 **break** 语句，但它也不需要，因为我们只是声明这两者相等。你也可以用 **if** 语句配合 **||** 运算符写出同样的东西。

![](img/ddddba3d039d43c8e99a6f6b423dd855_95_0.png)

## 循环

![](img/ddddba3d039d43c8e99a6f6b423dd855_96_0.png)

### 简而言之

- **while** 循环、**do-while** 循环和 **for** 循环都能让你以各种方式重复执行。

```
while(condition) { /* ... */ }
do { /*... */ } while(condition);
for(initialization; condition; update) { /* ... */ }
```

- 你可以随时用 **break** 关键字跳出循环，用 **continue** 关键字进入循环的下一次迭代。
- **foreach** 循环在这里不讨论，但会在下一章中讲到。

在本章中，我们将讨论 C# 语言中另一个非常强大的特性：循环。循环允许你多次重复执行代码段。本章将讨论三种循环，并在下一章讨论数组时介绍第四种。（在那里会更有意义。）

### while 循环

我们要讨论的第一种循环是 **while** 循环。**while** 循环会一遍又一遍地重复某些代码，只要某个条件为真。while 循环的构造方式看起来非常像 **if** 语句：

```
while( condition )
{
    // This code is repeated as long as the condition is true.
}
```

让我们从一个非常简单的例子开始，数到十：

```
int x = 1;
while(x <= 10)
{
    Console.WriteLine(x);
    x++;
}
```

