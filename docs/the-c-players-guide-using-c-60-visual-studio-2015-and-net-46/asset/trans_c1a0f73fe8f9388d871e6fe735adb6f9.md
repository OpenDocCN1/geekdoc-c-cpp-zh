

如果你需要那么多参数，应该花些时间想办法找到一种方法，将任务分解为更小的任务，每个任务处理的数据更少。

### 试一试！

反转数组。让我们编写一个使用方法来完成任务的程序。获取一个数组并反转其内容。例如，如果你有 1, 2, 3, 4, 5, 6, 7, 8, 9, 10，它将变成 10, 9, 8, 7, 6, 5, 4, 3, 2, 1。

要完成此任务，你将创建三个方法：一个用于创建数组，一个用于反转数组，一个用于在最后打印数组。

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

- 提示 #1：要交换两个值，你需要将一个变量的值放在临时位置以完成交换：

```csharp
// Swapping a and b.
int a = 3;
int b = 5;

int temp = a;
a = b;
b = temp;
```

- 提示 #2：找到要交换的正确索引可能是个挑战。使用一个从 0 开始、一直到数组长度除以 2 的 for 循环。循环中使用的数字将是要交换的第一个数字的索引，另一个则是数组长度减去索引再减 1。这是因为数组是从 0 开始计数的。基本上，你将交换 array[index] 与 array[arrayLength - index - 1]。

### 方法重载

使用方法时，一个酷炫但可能令人困惑的做法是创建多个同名方法。这称为方法重载，或简称重载。

## 第 15 章 方法

关键在于，虽然两个方法可以有相同的名称，但不能有相同的签名。方法的签名定义为方法名称与传入的参数类型和顺序的组合。请注意，这不包括参数的名称，只包括它们的类型。

例如，为了帮助说明什么是方法签名，请看下面的示例：

```csharp
static int Multiply(int a, int b) {
    return a * b;
}
```

它的签名如下所示：**Multiply(int, int)**。

只有使用不同的签名才能重载方法。例如，下面的代码可以工作：

```csharp
static int Multiply(int a, int b) {
    return a * b;
}
static int Multiply(int a, int b, int c) {
    return a * b * c;
}
```

这之所以可行，是因为两个乘法方法的参数数量不同，因此签名也不同。我们还可以定义一个没有参数的 **Multiply** 方法（**int Multiply()**），或者一个只有一个参数的方法（**int Multiply(int)**），不过在这种情况下，我无法想象这两个方法如何用零个或一个东西进行乘法运算。（嘿，这只是个示例！）同样，如果有需要，你也可以定义一个带有八个或十个参数的 **Multiply** 方法。

另外，如果参数类型不同，你可以拥有相同 *数量* 的参数：

```csharp
static int Multiply(int a, int b) {
    return a * b;
}
static double Multiply(double a, double b) {
    return a * b;
}
```

这之所以可行，是因为两个 **Multiply** 方法各自有自己的签名（**Multiply(int, int)** 和 **Multiply(double, double)**）。

下面的代码不可行：

```csharp
static int Multiply(int c, int d) // This won't work. It has the same signature.
{
    return c * d;
}
```

方法重载的妙处在于，你可以拥有许多方法，它们对不同类型的数据执行非常相似的工作（如上面的 int 乘法和 double 乘法），而不需要完全不同的方法名称。这使得任何使用该方法的人都更加轻松。通过不同的签名，C# 编译器可以轻松确定使用哪个重载方法。

在结束方法重载话题之前，我要提醒你，只有在尝试对不同类型的数据做完全相同的事情时才使用它。如果两个方法有相同的名称，它们应该执行本质上相同的任务。如果你知道一个方法的作用，那么即使另一个方法使用不同的数据，其作用也应该显而易见。如果不是这种情况，你应该完全使用不同的方法名称以避免混淆。

### 再探 Convert 和 Console 类

对 C# 中方法的工作原理有基本了解后，有必要再次讨论一些我们已经使用过的类。

例如，在 Console 类中，我们做过这样的事情：

```csharp
Console.WriteLine("Hello World!");
```

有了对方法的新认识，我们可以看到有一个 Console 类，其中定义了一个名为 WriteLine 的方法供我们调用。WriteLine 方法有一个参数，类型为字符串。我们传入字符串 "Hello World!"，方法便去执行它的工作。

不过，这正是我们使用方法的一个完美示例。因为有人已经创建了一个将内容写入控制台窗口的 WriteLine 方法，我们不需要担心它是如何实现的。我们只关心它能工作，并且易于使用。我们直接使用它，然后继续处理程序需要做的更有趣的事情。

我们在 Convert 类中也看到了类似的情况，我们也使用过它多次：

```csharp
int number = Convert.ToInt32("42");
```

Convert 类拥有大量方法，允许你将多种类型转换为其他类型。在上面的示例中，我们看到一个名为 ToInt32 的方法，它接受一个字符串作为参数。这个类广泛使用了方法重载，因为它有一个接受字符串的 ToInt32 方法，一个接受 double 的，一个接受 short 的，等等。

### XML 文档注释

在第 4 章中，我们介绍了注释的概念。我提到过，还有一种注释方式当时无法详细讨论。现在我们准备在这里讨论它。

在方法旁边添加注释来描述其功能是个好主意。这样，当你或其他人想要使用它时，可以轻松了解它的作用以及如何使用。这一点尤其重要，因为方法是设计为可重用的。

你可以使用第 4 章讨论的任何方法为方法添加注释，但如果你想描述方法的功能，还有一种额外的方式效果很好。（顺便说一句，这也适用于类、结构体、枚举以及我们稍后将讨论的其他内容。）这种额外的方式称为 XML 文档注释。

假设你有一个 **Multiply** 方法，就像我们刚才讨论的那样：

```csharp
public static int Multiply(int a, int b)
{
    return a * b;
}
```

要添加 XML 文档注释，请在方法上方输入三个正斜杠：
`///`

一旦你输入第三个正斜杠，Visual Studio 就会插入一个如下所示的大注释：

```
/// <summary>
///
/// </summary>
/// <param name="a"></param>
/// <param name="b"></param>
/// <returns></returns>
```

这就是你的 XML 文档注释。在 <summary> 和 </summary> 行之间，你可以添加方法功能的描述。在 param 标签之间，你可以描述每个参数的作用，在 returns 标签中，你可以添加返回值应为何。一个完整填充的示例可能如下所示：

```
/// <summary>
/// Takes two numbers and multiplies them together, returning the result.
/// </summary>
/// <param name="a">The first number to multiply</param>
/// <param name="b">The second number to multiply</param>
/// <returns>The product of the two input numbers</returns>
```

添加 XML 文档注释的好处是，我们可以立即在 IntelliSense 中看到这些信息，我们将在第 41 章讨论这一点。

### 关于递归你需要知道的最少内容

使用方法时，人们还有一种我认为值得在这里提及的技巧。这是一个有点复杂的技巧，所以现在你不需要掌握它。但值得提及，以便你在遇到它时知道它是什么，并开始思考它可能有什么用处。

这个技巧称为 *递归*，即在方法内部调用该方法本身。这是一个简单的示例（运行时会出错）：

```csharp
static void MethodThatUsesRecursion()
{
    MethodThatUsesRecursion();
}
```

这个示例会出错，因为它会不断进行更深层的方法调用。最终，它将耗尽用于进行更多方法调用的内存，程序将崩溃。

这个第一个示例的问题是，没有 *基准情况*。递归始终需要一个不再调用自身的状态，并且每次调用自身时，都应该越来越接近

