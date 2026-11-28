

如果你需要那么多参数，应该花些时间想办法想出一种方法，让你把任务分解成更小的任务，每个任务处理的数据更少。

## 试一试！

反转数组。让我们编写一个使用方法来完成任务的程序。获取一个数组并反转其内容。例如，如果你有 1, 2, 3, 4, 5, 6, 7, 8, 9, 10，它将变成 10, 9, 8, 7, 6, 5, 4, 3, 2, 1。

为此，你将创建三个方法：一个用于创建数组，一个用于反转数组，一个用于在最后打印数组。

你的 Main 方法大致如下：

```csharp
static void Main(string[] args)
{
    int[] numbers = GenerateNumbers();
    Reverse(numbers);
    PrintNumbers(numbers);
}
```

GenerateNumbers 方法应返回一个包含 10 个数字的数组。（加分项：修改方法，允许传入所需的长度，而不是始终固定为 10。）

PrintNumbers 方法只需使用 for 或 foreach 循环遍历数组，逐个打印其中的项。

Reverse 方法将是最难的。试试看，看看你能实现什么。如果卡住了，这里有几个提示：

### 提示 #1：要交换两个值，你需要将一个变量的值放在临时位置以完成交换：

```csharp
// Swapping a and b.
int a = 3;
int b = 5;

int temp = a;
a = b;
b = temp;
```

### 提示 #2：找到要交换的正确索引可能是个挑战。使用一个 for 循环，从 0 开始，一直到数组长度的一半。你在 for 循环中使用的数字将是要交换的第一个数字的索引，另一个则是数组长度减去索引再减 1。这是为了考虑到数组是从 0 开始的。基本上，你将交换 array[index] 与 array[arrayLength - index - 1]。

## 方法重载

使用方法时，一件酷炫但可能令人困惑的事情是创建多个同名方法。这称为方法重载，或简称重载。

## 98 第 15 章 方法

关键在于，虽然两个方法可以有相同的名称，但它们不能有相同的签名。方法的签名定义为方法名称与传入参数的类型和顺序的组合。请注意，这不包括参数的名称，只包括它们的类型。

举例来说，为了帮助说明什么是方法签名，请看下面的示例：

```csharp
static int Multiply(int a, int b) {
    return a * b;
}
```

它的签名如下：**Multiply(int, int)**。

你只能在使用不同签名的情况下重载方法。所以例如，下面的写法是可行的：

```csharp
static int Multiply(int a, int b) {
    return a * b;
}
static int Multiply(int a, int b, int c) {
    return a * b * c;
}
```

这可行是因为这两个乘法方法的参数数量不同，因此签名也不同。我们也可以定义一个没有参数的 **Multiply** 方法（**int Multiply()**），或者一个只有一个参数的 **Multiply** 方法（**int Multiply(int)**），不过就这个特定情况而言，我无法想象这两个方法中的任何一个如何用零个或一个东西来进行乘法运算。（嘿，这只是个示例！）同样，如果有需要，你也可以定义一个带有八个或十个参数的 **Multiply** 方法。

另外，你可以拥有相同 *数量* 的参数，只要它们的类型不同：

```csharp
static int Multiply(int a, int b) {
    return a * b;
}
static double Multiply(double a, double b) {
    return a * b;
}
```

这可行是因为这两个 **Multiply** 方法各自有自己的签名（**Multiply(int, int)** 和 **Multiply(double, double)**）。

下面的写法不可行：

```csharp
static int Multiply(int a, int b) {
    return a * b;
}
static int Multiply(int c, int d) // This won't work. It has the same signature.
{
    return c * d;
}
```

方法重载的神奇之处在于，你可以拥有许多方法，它们对不同类型的数据（如上面的 int 乘法和 double 乘法）执行非常相似的工作，而不需要完全不同的方法名称。这使得使用该方法的任何人都更容易。通过不同的签名，C# 编译器可以轻松确定使用哪个重载方法。

在离开方法重载话题之前，我要提醒你，只有在试图用不同类型的数据做完全相同的事情时才使用它。如果两个方法有相同的名称，它们应该执行本质上相同的任务。如果你知道一个方法的作用，那么另一个方法的作用也应该显而易见，即使它使用不同的数据。如果不是这种情况，你应该完全使用不同的方法名称以避免混淆。

## 再探 Convert 和 Console 类

对 C# 中方法工作原理有基本了解后，有必要再讨论一下我们已经使用过的一些类。

例如，在 Console 类中，我们做过这样的事情：

```csharp
Console.WriteLine("Hello World!");
```

凭借我们对方法的新知识，可以看到有一个 Console 类，其中定义了一个名为 WriteLine 的方法，我们调用它。WriteLine 方法有一个参数，是一个字符串。我们传入字符串 "Hello World!"，方法就去执行它的工作。

不过，这正是我们使用方法的完美示例。因为有人已经创建了一个 WriteLine 方法，它将内容写入控制台窗口，我们不需要担心它是如何做到的。我们只关心它能做到，并且易于使用。我们只需使用它，然后继续进行程序需要做的更有趣的事情。

我们在 Convert 类中也看到了类似的情况，我们也使用过它多次：

```csharp
int number = Convert.ToInt32("42");
```

Convert 类有大量方法，允许你将多种类型转换为其他类型。在上面的示例中，我们看到一个名为 ToInt32 的方法，它接受一个字符串作为参数。这个类广泛使用了方法重载，因为它有一个接受字符串的 ToInt32 方法，一个接受 double 的，一个接受 short 的，依此类推。

## XML 文档注释

在第 4 章中，我们介绍了注释的概念。我提到过还有一种注释方式，当时我们无法深入讨论。现在我们准备在这里讨论它。

在方法旁边添加注释来描述它的作用是个好主意。这样，当你或其他人想要使用它时，可以轻松了解它的作用以及如何使用。这尤其重要，因为方法是设计用来重复使用的。

你可以使用第 4 章讨论过的任何方法为方法添加注释，但如果你想描述方法的作用，还有一种方式效果非常好。（顺便说一句，这也适用于类、结构体、枚举以及我们稍后将讨论的其他内容。）这种额外的方式称为 XML 文档注释。

假设你有一个 **Multiply** 方法，就像我们刚才讨论的那样：

```csharp
public static int Multiply(int a, int b)
{
    return a * b;
}
```

要添加 XML 文档注释，请在方法上方输入三个正斜杠：
`///`

一旦你输入第三个正斜杠，Visual Studio 就会插入一个看起来像这样的大注释：

```
/// <summary>
/// 
/// </summary>
/// <param name="a"></param>
/// <param name="b"></param>
/// <returns></returns>
```

这就是你的 XML 文档注释。在 <summary> 和 </summary> 行之间，你可以添加对方法作用的描述。在 **param** 标签之间，你可以描述方法中每个参数的作用，并在 **returns** 标签中添加返回值应为何物。一个完整填写的示例可能如下：

```
/// <summary>
/// Takes two numbers and multiplies them together, returning the result.
/// </summary>
/// <param name="a">The first number to multiply</param>
/// <param name="b">The second number to multiply</param>
/// <returns>The product of the two input numbers</returns>
```

添加 XML 文档注释的好处是，我们可以立即在 IntelliSense 中看到这些信息，我们将在第 41 章讨论。

## 关于递归你需要知道的最少内容

人们在使用方法时还有一种技巧，我认为值得在这里提及。这是一种相当复杂的技巧，所以现在你不需要掌握它。但值得提及，以便你在遇到它时知道它是什么，并可以开始思考它可能有什么用处。

这种技巧称为 *递归*，即在方法内部调用该方法本身。下面是一个平凡的示例（运行时会发生错误）：

```csharp
static void MethodThatUsesRecursion()
{
    MethodThatUsesRecursion();
}
```

这个示例会出问题，因为它会不断进行更深层次的方法调用。最终，它将耗尽用于进行更多方法调用的内存，程序将崩溃。

这个第一个示例的问题是没有 *基础情况*。递归始终需要一个不再调用自身的状态，并且每次调用自身时，都应该越来越接近

