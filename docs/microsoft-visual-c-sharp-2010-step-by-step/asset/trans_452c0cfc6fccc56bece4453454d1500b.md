

## 使用数组参数

假设你想编写一个方法来确定作为参数传递的一组值中的最小值。一种方法是使用数组。例如，要查找多个 int 值中的最小值，你可以编写一个名为 Min 的静态方法，其单个参数表示一个 int 值数组：

```csharp
class Util
{
    public static int Min(int[] paramList)
    {
        if (paramList == null || paramList.Length == 0)
            throw new ArgumentException("Util.Min: not enough arguments");
        int currentMin = paramList[0];
        foreach (int i in paramList)
        {
            if (i < currentMin)
                currentMin = i;
        }
        return currentMin;
    }
}
```

> 注意 ArgumentException 类专门设计为当方法提供的参数不满足方法要求时由方法抛出。

要使用 Min 方法查找两个 int 值中的最小值，请编写以下代码：

```csharp
int[] array = new int[2];
array[0] = first;
array[1] = second;
int min = Util.Min(array);
```

要使用 Min 方法查找三个 int 值中的最小值，请编写以下代码：

```csharp
int[] array = new int[3];
array[0] = first;
array[1] = second;
array[2] = third;
int min = Util.Min(array);
```

可以看出，这种解决方案避免了大量重载的需求，但代价是：你需要编写额外代码来填充传入的数组。不过，可以通过使用 params 关键字声明 params 数组，让编译器为你编写部分代码。

### 声明 params 数组

你将 params 关键字用作数组参数修饰符。例如，下面是 Min 的另一种形式——这次将其数组参数声明为 params 数组：

```csharp
class Util
{
    public static int Min(params int[] paramList)
    {
        // code exactly as before
    }
}
```

params 关键字对 Min 方法的影响是允许你使用任意数量的整数参数来调用它。例如，要查找两个整数值中的最小值，请编写以下代码：

```csharp
int min = Util.Min(first, second);
```

编译器将此调用转换为类似于以下内容的代码：

```csharp
int[] array = new int[2];
array[0] = first;
array[1] = second;
int min = Util.Min(array);
```

要查找三个整数值中的最小值，请编写此处所示的代码，编译器也会将其转换为使用数组的相应代码：

```csharp
int min = Util.Min(first, second, third);
```

对 Min 的两次调用（一次带两个参数，另一次带三个参数）都解析为带 params 关键字的同一个 Min 方法。而且你可能已经猜到，你可以使用任意数量的 int 参数调用此 Min 方法。编译器只需计算 int 参数的数量，创建该大小的 int 数组，用参数填充数组，然后通过传递单个数组参数来调用该方法。

![](img/463ad6792591f4a313df4fe3bda5f9d3_251_0.png)

> **注意** C 和 C++ 程序员可能会将 params 识别为头文件 stdarg.h 中 varargs 宏的类型安全等效项。

关于 params 数组，有几点值得注意：

- 不能在多维数组上使用 params 关键字。以下示例中的代码无法编译：

```csharp
// compile-time error
public static int Min(params int[,] table)
...
```

不能仅根据 `params` 关键字重载方法。`params` 关键字不构成方法签名的一部分，如以下示例所示：

```csharp
// compile-time error: duplicate declaration
public static int Min(int[] paramList)
...
public static int Min(params int[] paramList)
...
```

不允许在 `params` 数组上指定 `ref` 或 `out` 修饰符，如以下示例所示：

```csharp
// compile-time errors
public static int Min(ref params int[] paramList)
...
public static int Min(out params int[] paramList)
...
```

`params` 数组必须是最后一个参数。（这意味着每个方法只能有一个 `params` 数组。）请考虑以下示例：

```csharp
// compile-time error
public static int Min(params int[] paramList, int i)
...
```

非 `params` 方法始终优先于 `params` 方法。这意味着如果需要，你仍然可以为常见情况创建方法的重载版本。例如：

```csharp
public static int Min(int leftHandSide, int rightHandSide)
...
public static int Min(params int[] paramList)
...
```

当使用两个 `int` 参数调用时，将使用 `Min` 方法的第一个版本。如果提供任何其他数量的 `int` 参数，将使用第二个版本。这包括不带参数调用方法的情况。

添加非 `params` 数组方法可能不是一种有用的优化技术，因为编译器不必创建和填充如此多的数组。

编译器会检测并拒绝任何可能存在歧义的重载。例如，以下两个 `Min` 方法存在歧义；如果传递两个 `int` 参数，不清楚应该调用哪一个：

```csharp
// compile-time error
public static int Min(params int[] paramList)
...
public static int Min(int, params int[] paramList)
...
```

## 使用 params object[]

int 类型的参数数组非常有用，因为它允许你在方法调用中传递任意数量的 int 参数。但是，如果不仅参数数量变化，参数类型也变化，该怎么办呢？C# 也有解决此问题的方法。该技术基于以下事实：object 是所有类的根，且编译器可以生成代码，通过装箱将值类型（非类的内容）转换为对象，如第 8 章“理解值和引用”中所述。你可以使用 object 类型的参数数组来声明接受任意数量 object 参数的方法，从而允许传入的参数为任何类型。请看以下示例：

```csharp
class Black
{
    public static void Hole(params object[] paramList)
    {
        ...
}
```

我将此方法命名为 Black.Hole，因为没有参数能从中逃脱：

- 可以不向该方法传递任何参数，在这种情况下，编译器将传递长度为 0 的 object 数组：

```csharp
Black.Hole();
// converted to Black.Hole(new object[0]);
```

> 提示 使用 foreach 语句尝试遍历长度为零的数组是完全安全的。

- 可以通过将 null 作为参数传递来调用 Black.Hole 方法。数组是引用类型，因此允许使用 null 初始化数组：

```csharp
Black.Hole(null);
```

- 可以将实际数组传递给 Black.Hole 方法。换句话说，你可以手动创建编译器通常创建的数组：

```csharp
object[] array = new object[2];
array[0] = "forty two";
array[1] = 42;
Black.Hole(array);
```

- 可以将任何其他不同类型的参数传递给 Black.Hole 方法，这些参数将自动包装在 object 数组中：

```csharp
Black.Hole("forty two", 42);
// converted to Black.Hole(new object[]{"forty two", 42});
```

## Console.WriteLine 方法

Console 类包含许多 WriteLine 方法的重载。其中一个重载如下所示：

```csharp
public static void WriteLine(string format, params object[] arg);
```

此重载使 WriteLine 方法能够支持包含占位符的格式字符串参数，每个占位符在运行时都可以替换为任何类型的变量。以下是调用此方法的示例：

```csharp
Console.WriteLine("Forename:{0}, Middle Initial:{1}, Last name:{2}, Age:{3}", fname, mI, lname, age);
```

编译器将此调用解析为以下内容：

```csharp
Console.WriteLine("Forename:{0}, Middle Initial:{1}, Last name:{2}, Age:{3}", new object[4] { fname, mI, lname, age });
```

## 使用 params 数组

在以下练习中，你将实现并测试一个名为 Util.Sum 的静态方法。此方法的目的是计算传递给它的可变数量的 int 参数的总和，并将结果作为 int 返回。你将通过编写接受 params int[] 参数的 Util.Sum 来实现此功能。你将对 params 参数实现两个检查，以确保 Util.Sum 方法完全健壮。然后，你将使用各种不同的参数调用 Util.Sum 方法进行测试。

### 编写 params 数组方法

- 1. 如果 Microsoft Visual Studio 2010 未运行，请启动它。

- 2. 打开 ParamsArray 项目，位于你的文档文件夹中的 \Microsoft Press\Visual CSharp Step By Step(Chapter 11)\ParamArrays 文件夹中。

- 3. 在代码和文本编辑器窗口中显示 Util.cs 文件。

Util.cs 文件包含 ParamsArray 命名空间中名为 Util 的空类。

- 4. 向 Util 类添加名为 Sum 的公共静态方法。

Sum 方法返回一个 int 并接受一个 int 值的 params 数组。Sum 方法应如下所示：

```csharp
public static int Sum(params int[] paramList)
{
}
```

实现 Sum 方法的第一步是检查 paramList 参数。除了包含一组有效的整数外，它还可以是 null 或长度为零的数组。在这两种情况下，计算总和都比较困难，因此最佳选择是抛出 ArgumentException。（你可能会争辩说长度为零的数组中整数的总和为 0，但在此示例中，我们将此情况视为异常。）

