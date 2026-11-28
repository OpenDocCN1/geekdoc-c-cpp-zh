

如果方法的返回类型是 void，则不需要在任何地方使用 return 关键字，但仍可以单独使用它来提前返回：

```csharp
static void DoSomething()
{
    int aNumber = 1;
    if(aNumber == 2)
    {
        return;
    }
    Console.WriteLine("This only gets printed if the 'return' statement wasn't executed.");
}
```

一旦执行到 return 语句，执行流程会立即返回到调用方法的位置——方法中不会再执行其他内容。

不能将方法的返回类型设为 var。必须始终显式指定类型。

## 向方法传递内容

有时，我们希望方法使用某些特定信息来执行操作。我们可以将希望方法处理的内容放在括号内，传递给方法。之前，我们创建了一个名为 CountToTen 的方法，它只是简单地打印出 1 到 10 的数字。我们可以创建一个替代方法，要求你提供要计数到的数字。然后，该方法可以用于计数到 10、25、1000 或任何其他数字。

要做到这一点，我们需要一种方法来传递信息供方法使用。在定义方法时，通过在括号内放置变量列表来实现这一点。我们修改后的 CountToTen 方法版本（适用于任何数字）可能如下所示：

```csharp
static void Count(int numberToCountTo)
{
    for(int current = 1; current <= numberToCountTo; current++)
    {
        Console.WriteLine(current);
    }
}
```

在定义方法的位置，你需要标识变量的类型并为其命名，以便在整个方法中使用。这种特定类型的变量称为参数。变量 numberToCountTo 是一个参数。

当调用带有参数的方法时，你通过将值放在括号内来“传入”或传递值给方法：

```csharp
Count(5);
Count(15);
```

这段代码结合之前的示例，将首先打印出 1 到 5 的数字，然后打印出 1 到 15 的数字。

与返回值一样，参数必须具有显式类型。不能使用 var。

## 传递多个参数

你也可以创建一个传递多个参数的方法。列出的所有参数——括号内的所有内容——称为参数列表。下面的代码是一个简单示例，将两个数字传递给 Multiply 方法，将它们相乘并返回结果：

```csharp
static int Multiply(int a, int b)
{
    return a * b;
}
```

这样拥有多个参数非常常见。参数数量有一个技术限制（略多于 65,500 个），但实际限制要低得多。大多数程序员在参数数量甚至还没达到 10 个之前就会开始抱怨方法的参数过多。如果你需要那么多参数，应该花些时间想办法将任务分解为更小的任务，每个任务只需要处理更少的数据。

> **试一试！**
> **反转数组。** 让我们编写一个使用方法来完成任务的程序。让我们取一个数组并反转其内容。例如，如果你有 1, 2, 3, 4, 5, 6, 7, 8, 9, 10，它将变成 10, 9, 8, 7, 6, 5, 4, 3, 2, 1。
>
> 要完成此任务，你将创建三个方法：一个用于创建数组，一个用于反转数组，一个用于在最后打印数组。
>
> 你的 **Main** 方法大致如下：
>
> ```csharp
> static void Main(string[] args)
> {
>     int[] numbers = GenerateNumbers();
>     Reverse(numbers);
>     PrintNumbers(numbers);
> }
> ```
>
> **GenerateNumbers** 方法应返回一个包含 10 个数字的数组。（加分项：修改方法，允许传入所需长度，而不是始终固定为 10。）
>
> **PrintNumbers** 方法应使用 **for** 或 **foreach** 循环打印数组中的每个项目。
>
> **Reverse** 方法将是最难的。试试看，看看你能实现什么。如果卡住了，这里有几个提示：
>
> - **提示 #1：** 要交换两个值，你需要将一个变量的值放在临时位置以完成交换：
>
>   ```csharp
>   // Swapping a and b.
>   int a = 3;
>   int b = 5;
>
>   int temp = a;
>   a = b;
>   b = temp;
>   ```
>
> - **提示 #2：** 获取要交换的正确索引可能是个挑战。使用一个 **for** 循环，从 0 开始，一直到数组长度的一半。你在 **for** 循环中使用的数字将是要交换的第一个数字的索引，另一个则是数组长度减去索引再减 1。这是为了考虑到数组是从 0 开始的。基本上，你将交换 **array[index]** 与 **array[arrayLength - index - 1]**。

## 方法重载

使用方法时，一件酷炫但可能令人困惑的事情是创建多个同名方法。这称为*方法重载*或简称*重载*。

虽然两个方法可以有相同的名称，但它们不能有相同的*签名*。方法的签名定义为方法名称与传入参数的类型和顺序的组合。请注意，这*不*包括参数的名称，只包括它们的类型。

为了帮助说明什么是方法签名，请看以下示例：

```csharp
static int Multiply(int a, int b)
{
    return a * b;
}
```

它的签名如下所示：**Multiply(int, int)**。

只有使用不同的签名才能重载方法。例如，以下代码可行：

```csharp
static int Multiply(int a, int b)
{
    return a * b;
}
static int Multiply(int a, int b, int c)
{
    return a * b * c;
}
```

这样可行是因为两个 Multiply 方法的参数数量不同，因此签名也不同。我们也可以定义一个没有参数的 Multiply 方法（**int Multiply()**），或者一个只有一个参数的 Multiply 方法（**int Multiply(int)**），不过在这种情况下，我无法想象这两个方法中的任何一个如何用零个或一个东西来进行乘法。（嘿，这只是个示例！）同样，如果有需要，你可以定义一个带有八个或十个参数的 Multiply 方法。

此外，如果参数类型不同，你可以拥有相同数量的参数：

```csharp
static int Multiply(int a, int b)
{
    return a * b;
}
static double Multiply(double a, double b)
{
    return a * b;
}
```

这样可行是因为两个 Multiply 方法各自拥有自己的签名（**Multiply(int, int)** 和 **Multiply(double, double)**）。

以下代码不可行：

```csharp
static int Multiply(int a, int b)
{
    return a * b;
}
static int Multiply(int c, int d) // This won't work. It has the same signature.
{
    return c * d;
}
```

方法重载的妙处在于，你可以拥有许多方法，它们对不同类型的数据执行非常相似的工作（如上述的 **int** 乘法和 **double** 乘法），而不需要完全不同的方法名称。通过不同的签名，C# 编译器可以轻松确定使用哪个重载方法。

只有在使用不同类型的数据尝试做完全相同的事情时，才应该重载方法。如果两个方法具有相同的名称，它们应该执行本质上相同的任务。如果你知道一个方法的作用，那么另一个方法的作用也应该显而易见，即使它使用略有不同的数据。如果不是这种情况，你应该完全使用不同的方法名称以避免混淆。

## 再探 Convert 和 Console 类

在对 C# 中方法工作原理有基本了解后，值得再次讨论一些我们已经使用过的类。例如，在 Console 类中，我们做过这样的事情：

```csharp
Console.WriteLine("Hello World!");
```

凭借我们对方法的新认识，我们可以看到有一个 Console 类，其中有一个名为 WriteLine 的方法供我们调用。WriteLine 方法有一个参数，即一个字符串。我们传入字符串 "Hello World!"，然后该方法就去执行它的工作。

这是我们使用方法的完美示例。因为有人已经制作了一个将内容写入控制台窗口的 WriteLine 方法，我们不需要自己编写，也不需要担心它实际如何执行工作。我们只关心它能完成工作，并且易于使用。这让我们可以专注于程序中更独特或更有趣的部分。

我们在 Convert 类中也看到了类似的情况，我们也使用过该类多次：

```csharp
int number = Convert.ToInt32("42");
```

Convert 类拥有大量方法，允许你将多种类型转换为其他类型。在上面的示例中，我们看到一个名为 ToInt32 的方法，它接受一个字符串作为参数。这个类广泛使用了方法重载，因为它有一个接受字符串的 ToInt32 方法，一个接受 double 的，一个接受 short 的，等等。

## XML 文档注释

在第 4 章中，我们介绍了注释的概念。我提到过，还有一种额外的注释方式，当时我们无法详细讨论。现在我们准备在这里讨论它。

在方法旁边添加注释来描述它的作用是个好主意。这样，当你或其他人想要使用它时，可以轻松了解它的作用以及如何让它工作。这一点尤其重要，因为方法是设计用于重复使用的。

你可以使用第 4 章中讨论的任何方法为方法添加注释，但还有一种额外的方法在你试图描述方法作用时效果非常好。（顺便说一句，这也适用于我们稍后将讨论的类、结构体、枚举等。）这种额外的方式称为 XML 文档注释。

假设你有一个像我们刚才讨论的 Multiply 方法：

```csharp
public static int Multiply(int a, int b)
{
    return a * b;
}
```

要添加 XML 文档注释，请在方法上方输入三个正斜杠：///

一旦你输入第三个正斜杠，Visual Studio 就会插入一个看起来像这样的大注释：

```csharp
/// <summary>
/// </summary>
```

