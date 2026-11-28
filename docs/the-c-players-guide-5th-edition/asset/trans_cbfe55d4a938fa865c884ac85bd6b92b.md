

## STACK ALLOCATIONS

C# 数组是引用类型。数组类型的变量仅保存一个引用，而数据存储在堆上的某个位置。这种行为在几乎所有情况下不仅可以接受，而且是可取的。但需要时，你可以使用 **stackalloc** 关键字要求程序在栈上而不是堆上分配数组局部变量：

```
public unsafe void DoSomething()
{
    int* numbers = stackalloc int[10];
}
```

你只能在不安全上下文中这样做，仅适用于局部变量，且仅适用于非托管类型。当达到 **stackalloc** 行时，将为该方法在栈上额外分配 40 字节（10 个 **int** 每个 4 字节）。当代码从 DoSomething() 返回时，当方法在栈上的帧被移除时，此内存会自动释放。它不需要垃圾回收器来处理。

## FIXED-SIZE ARRAYS

使用非托管语言（例如 C 和 C++）编写的代码时，你有时希望共享整个数据结构。当结构体持有指向其他位置数据的数组引用时，就会出现一个复杂情况。结构体的数据不是连续的，这使得无法与非托管代码共享。考虑带有数组引用的结构体：

```
public struct S
{
    public int Value1;
    public int Value2;
    public int[] MoreValues;
}
```

替代方案是 **固定大小数组** 或 **固定大小缓冲区**，它必须始终保持相同大小，但将数据存储在结构体内部，而不是堆上的其他位置：

```
public unsafe struct S
{
    public int Value1;
    public int Value2;
    public fixed int MoreValues[10];
}
```

此结构体将所有数据保持在一起，没有指向其他位置的引用。

运行时不会对这些数组执行索引边界检查，就像它对常规数组所做的那样。你可以访问 **MoreValues**[33] 而不会抛出异常，从而访问随机内存。越过数组末尾可能会导致严重问题，因此得名“不安全”。

## THE SIZEOF OPERATOR

**sizeof** 运算符允许你引用非托管类型的字节大小，而无需自己计算：

```
byte[] byteArray = new byte[sizeof(int) * 4];
```

对于 `int`、`double` 和 `bool` 等内置类型，该类型是常量值。编译器在编译时甚至会将 `sizeof(int)` 替换为 `4`。在这些情况下，你可以在代码中任何地方使用 `sizeof`。如果你忘记某个东西的大小，这是一个方便的工具：

```
Console.WriteLine(sizeof(double));
```

`sizeof` 的主要用途是在不安全代码中，帮助你计算更复杂对象的大小。对于非内置类型，这只能在不安全上下文中使用。`sizeof` 在处理复杂结构体时特别有用，因为它们的大小并不总是显而易见。例如，`sizeof(long)` 是 8，`sizeof(bool)` 是 1，但 `sizeof(LongAndBool)` 是多少？

```
struct LongAndBool
{
    long a;
    bool b;
}
```

是 16，而不是 9！系统可能会在结构体的开头、中间和结尾添加填充字节。CPU 通常处理大于单个字节的块（64 位机器上为 64 位或 8 字节），并通过填充将数据对齐到这些边界，使其更高效。`sizeof` 运算符揭示了结构体的实际大小。

C# 确实提供了工具，允许你在内存中显式布局结构体的成员，以应对你需要它的罕见情况。

## THE NINT AND NUINT TYPES

在 C# 中，基本整数类型始终具有相同的大小。但在本机代码中，有时 `int` 的大小取决于所使用的硬件。`int` 在 32 位机器上可能是 32 位，在 64 位机器上可能是 64 位。为解决此问题，你可以使用 `nint`（本机 int）或 `nuint`（本机 uint）类型。这些本质上是根据硬件编译为不同类型的整数，这有助于你的 C# 代码更好地与正在尝试调用的本机代码对齐。

## CALLING NATIVE CODE WITH PLATFORM INVOCATION SERVICES

平台调用服务（Platform Invocation Services，简称 P/Invoke）允许你的托管 C# 代码直接调用本机（非托管、非 .NET）代码。它让你能够调用本机代码，包括 C 和 C++ 库，以及操作系统调用。C# 的托管世界与非托管世界截然不同，这意味着使用 P/Invoke 在两者之间进行转换和跨边界封送数据可能会变得复杂。

下面是一个简单的例子。假设我们有一些 C 代码，定义了一个将两个整数相加的 `add` 函数。在 C 代码中，你需要确保此方法从 DLL 中导出（这是 C 书的主题，而非 C# 书）。在 C# 代码中，你可以使用 `extern` 关键字和 `DllImport` 特性（第 47 级）为此函数创建一个包装器：

```
public static class DllWrapper
{
    [DllImport("MyDll.dll", EntryPoint="add")]
    internal static extern int Add(int a, int b);
}
```

`extern` 关键字表示该方法的主体在 C# 代码之外定义。你根本不提供主体，只需在行尾加上分号即可。`DllImport` 特性（第 47 级）指示调用 Add 时要使用的本机库和方法。（如果方法名称完全匹配，则不需要 EntryPoint。）

所有 extern 方法都必须是 static，出于安全考虑，你通常不希望将它们设为 public。

对 DllWrapper.Add(3, 4) 的调用会将这两个 int 参数发送到非托管库，调用本机 add 方法，并返回结果。

这个例子很简单；实际示例通常要复杂得多。即使只是获取签名和配置 DllImport 特性也可能是一件非常头疼的事情。网站 http://www.pinvoke.net 可以帮助你做到这一点。

| 知识检查 | 不安全代码 | 25 XP |
|---|---|---|

通过以下问题检验你的知识：

- 1. 判断题。不安全代码本质上是危险的。
- 2. 哪个关键字使某物成为不安全上下文？
- 3. 哪个关键字将引用固定在位？
- 4. 如何表示指向 int 的指针类型？

答案：(1) False。(2) unsafe。(3) fixed。(4) int*。

## 第 47 级

## 其他语言特性

### 速通

- `yield return` 在不创建类似 `List` 的容器的情况下生成枚举器。
- `const` 定义无法更改的编译时常量。
- 特性允许你将元数据应用于类型及其成员。
- 反射允许你在程序运行时检查代码。
- `nameof` 运算符获取类型或成员的字符串表示形式。
- `protected internal` 和 `private protected` 可访问性修饰符是高级可访问性修饰符，可让你更好地控制谁可以查看类型的成员。
- 位移运算符允许你在数据中操作单个位。
- `IDisposable` 允许你在对象被垃圾回收前在其上运行自定义逻辑。
- C# 定义了各种预处理器指令，用于向编译器提供指令。
- 你可以访问程序启动时提供的命令行参数。
- 类可以设为 `partial`，允许它们跨多个文件定义。
- （危险的）`goto` 关键字允许你立即跳转到方法中的另一个位置。
- 泛型变体管理类型参数的继承如何影响泛型类型本身。
- 检查上下文在溢出时会抛出异常。未检查上下文不会。
- 易变字段确保在多线程访问时读取和写入按预期顺序发生。

这是最后一个直接处理 C# 语言特性的级别。它涵盖了在其他级别中没有位置的各种特性。有些特性很小，不值得单独设立一个级别。其他特性虽然相对较大，但很少使用，因此在这本书中不值得占用许多页面。

## ITERATORS AND THE YIELD KEYWORD

IEnumerable<T> 和 IEnumerator<T> 的概念很简单：一次呈现一个项目，直到到达数据末尾。大多数情况下，当 IEnumerable<T> 出现时，是因为你正在使用某些现有集合类型，例如数组、List<T> 或 Dictionary<T>。迭代器是创建 IEnumerable<T> 的另一种方式。虽然你可以实现 IEnumerable<T> 接口（它很小），但许多 C# 程序员发现迭代器更简单。迭代器是一种特殊方法，它会一次生成或“产出”值。在这里，“yield”一词的意思是“生成或提供”，就像你在农业语境中看到的那样。以下是一个迭代器方法，它生成 1 到 10 的数字的 IEnumerable<T>：

```
IEnumerable<int> SingleDigits()
{
    for (int number = 1; number <= 10; number++)
        yield return number;
}
```

这将返回一个 IEnumerable<int>，你可以在 foreach 循环中使用它：

```
foreach (int number in SingleDigits())
    Console.WriteLine(number);
```

迭代器方法是惰性求值的。它不会立即生成整个项目集合。只有在请求项目时，SingleDigits 中的足够代码才会运行以遇到下一个 yield return 语句。当 foreach 循环需要第一个项目时，此方法将运行足够的代码以到达 yield return 语句。下次需要数字时，方法中的执行将从上次停止的位置恢复，并运行直到第二次到达 yield return。这将重复，直到所有十个数字都已生成且 SingleDigits 方法结束，或者 foreach 循环停止请求更多数字。

你可以在迭代器中包含任何逻辑，包括多个 yield return 语句。

yield break; 语句会导致序列在到达方法的右花括号之前结束。

迭代器不必完成。你可以无限期地生成项目序列。例如，此代码将无限期生成序列 -1, +1, -1, +1, ...：

```
IEnumerable<int> AlternatingPattern()
{
    while (true)
    {
        yield return -1;
        yield return +1;
    }
}
```

无论你走多远，总会有更多项目可生成。而且值得注意的是，这不会占用任何内存，因为项目是按需生成的。

另一方面，如果你尝试将整个 IEnumerable<int> 实体化为列表，或期望 foreach 循环找到末尾，则麻烦正在潜伏。这会耗尽内存：

```
List<int> numbers = AlternatingPattern().ToList();
```

而此代码将永远不会终止：

