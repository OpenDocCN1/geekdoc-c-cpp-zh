

## Readonly structs

当你从属性返回值类型时，调用者会收到一个副本。设置此值类型的属性只会更改副本；原始值不会更改。这可能会让访问该属性的开发人员感到困惑。这就是为什么结构体的准则定义值类型应该是不可变的。当然，此准则并不适用于所有值类型，因为 int、short、double... 不是不可变的，ValueTuple 也不是不可变的。但是，大多数结构体类型都实现为不可变的。

当你使用 C# 7.2 时，readonly 修饰符可以应用于结构体，因此编译器保证结构体的不可变性。当你使用 C# 7.2 时，先前定义的类型 Dimensions 可以声明为 readonly，因为它只包含更改其成员的构造函数。属性只包含 get 访问器，因此无法更改（代码文件 ReadOnlyStructSample/Dimensions.cs）：

```csharp
public readonly struct Dimensions
{
    public double Length { get; }
    public double Width { get; }

    public Dimensions(double length, double width)
    {
        Length = length;
        Width = width;
    }

    public double Diagonal => Math.Sqrt(Length * Length + Width * Width);
}
```

使用 readonly 修饰符后，如果类型包含在对象创建后应用于字段或属性的更改，编译器会报错。使用此修饰符，编译器可以生成优化后的代码，在传递结构体时不复制其内容；相反，编译器使用引用，因为它永远不会更改。

## Structs and Inheritance

结构体不是为继承而设计的。这意味着无法从结构体继承。唯一的例外是，结构体与 C# 中的其他每种类型一样，最终都派生自类 System.Object。因此，结构体也可以访问 System.Object 的方法，甚至可以在结构体中重写它们；一个明显的示例是重写 ToString 方法。结构体的实际继承链是：每个结构体都派生自类 System.ValueType，而 System.ValueType 又派生自 System.Object。ValueType 并未向 object 添加任何新成员，但提供了基类中某些成员的重写实现，这些实现更适合结构体。请注意，不能为结构体提供不同的基类：每个结构体都派生自 ValueType。

> NOTE 仅在将结构体用作对象时，才会从 System.ValueType 继承。无法用作对象的结构体是 ref structs。这些类型自 C# 7.2 起即可用。此功能将在本章后面的“ref structs”部分中解释。

> NOTE 比较结构值时，最好实现接口 IEquatable<T>。此接口将在第 6 章中讨论。

## Constructors for Structs

可以以类似于为类定义构造函数的方式为结构体定义构造函数。

也就是说，默认构造函数（将所有字段初始化为零值）始终隐式存在，即使你提供了带参数的其他构造函数也是如此。你不能为结构体创建自定义默认构造函数。

```csharp
public Dimensions(double length, double width)
{
    Length = length;
    Width = width;
}
```

顺便说一句，你可以像为类一样为结构体提供 Close 或 Dispose 方法。Dispose 方法将在第 17 章中详细讨论。

## ref structs

结构体并不总是放在栈上。它们也可以存在于堆上。你可以将结构体赋值给对象，这会导致在堆上创建一个对象。这种行为对某些类型来说可能是个问题。在 .NET Core 2.1 中，Span 类型允许访问栈上的内存。Span 类型的副本需要是原子的。只有当类型保持在栈上时，才能保证这一点。此外，Span 类型可以在其字段中使用托管指针。将此类指针放在堆上可能会在垃圾回收器运行时导致应用程序崩溃。因此，需要保证类型保持在栈上。

通过新的 C# 7.2 语言构造，引用类型存储在堆上，值类型通常存储在栈上，但也可以存储在堆上。还有一种第三种类型可用——一种只能存在于栈上的值类型。

这种类型是通过将 ref 修饰符应用于结构体来创建的，如下面的代码片段所示。你可以添加属性、值和引用类型的字段以及方法——就像其他结构体一样（代码文件 RefStructSample/ValueTypeOnly.cs）：

```csharp
ref struct ValueTypeOnly
{
    //...
}
```

使用此类型无法做到的是将其赋值给对象——例如，调用 Object 基类的方法，如 ToString。这会导致装箱并创建引用类型，而这种类型不允许这样做。

> NOTE 在大多数应用程序中，你不需要创建自定义 ref struct 类型。但是，对于需要减少垃圾回收的高性能应用程序，则需要这种类型。要了解有关 ref struct 及其创建原因的更多信息，以及有关 ref 返回和 ref 局部变量的信息，你应该阅读第 17 章，其中详细介绍了 Span 类型以及更多关于 ref 的信息。

## PASSING PARAMETERS BY VALUE AND BY REFERENCE

假设你有一个名为 A 的类型，其中包含一个名为 X 的 int 类型属性。ChangeA 方法接收一个 A 类型的参数，并将 X 的值更改为 2（代码文件 PassingByValueAndReference/Program.cs）：

```csharp
public static void ChangeA(A a)
{
    a.X = 2;
}
```

Main 方法创建一个 A 类型的实例，将 X 初始化为 1，并调用 ChangeA 方法：

```csharp
static void Main()
{
    A a1 = new A { X = 1 };
    ChangeA(a1);
    Console.WriteLine($"a1.X: {a1.X}");
}
```

你猜输出会是什么？1 还是 2？

答案是……这取决于情况。你需要知道 A 是类还是结构体。我们先从 A 作为结构体开始：

```csharp
public struct A
{
    public int X { get; set; }
}
```

结构体是按值传递的；因此，ChangeA 方法中的变量 a 会获取放置在栈上的变量 a1 的副本。只有副本会被更改，并在 ChangeA 方法结束时销毁。a1 的内容永远不会更改，保持为 1。

当 A 作为类时，情况完全不同：

```csharp
public class A
{
    public int X { get; set; }
}
```

类是按引用传递的。这样，a 是一个引用与变量 a1 相同的堆上对象的变量。当 ChangeA 更改 a 的 X 属性值时，更改会反映到 a1.X，因为它们是同一个对象。在这里，结果是 2。

> NOTE 为了避免在更改成员时类和结构体之间行为不同而产生的混淆，最好将结构体设为不可变。如果结构体只包含不允许更改状态的成员，你就不会陷入这种混乱的情况。当然，将结构体类型设为不可变的规则总是有例外。ValueTuple 在公共 C# 7 中被实现为可变结构体。但是，对于 ValueTuple，公共成员是字段而不是属性（这也是违反提供公共字段准则的另一种情况）。由于元组的重要性，以及它们与 int 和 float 类似的使用方式，这违反一些准则是充分理由的。

## ref Parameters

你也可以按引用传递结构体。通过向 ChangeA 方法的声明添加 ref 修饰符，变量会按引用传递——即使 A 是结构体类型：

```csharp
public static void ChangeA(ref A a)
{
    a.X = 2;
}
```

从调用方的角度来看，了解这一点也很好，因此对于应用了 ref 修饰符的方法参数，在调用方法时也需要添加 ref：

```csharp
static void Main()
{
    A a1 = new A { X = 1 };
    ChangeA(ref a1);
    Console.WriteLine($"a1.X: {a1.X}");
}
```

现在结构体是按引用传递的，与类类型类似，因此结果是 2。

如果将 ref 修饰符与类类型一起使用会怎样？让我们将 ChangeA 方法的实现更改为：

```csharp
public static void ChangeA(A a)
{
    A.X = 2;
    a = new A { X = 3 };
}
```

当 A 是类类型时，现在可以期望什么结果？当然，Main 方法的结果不会是 1，因为类类型是按引用传递的。将 a.X 设置为 2，原始对象 a1 会被更改。但是，下一行 a = new A { X = 3 } 现在在堆上创建了一个新对象，a 引用新对象。Main 方法中使用的变量 a1 仍然引用值为 2 的旧对象。ChangeA 方法结束后，堆上的新对象未被引用，可以被垃圾回收。因此，这里的结果是 2。

当将 ref 修饰符与 A 作为类类型一起使用时，传递的是对引用的引用（或在 C++ 术语中，指向指针的指针），这允许分配新对象，并且 Main 方法显示结果为 3：

```csharp
public static void ChangeA(ref A a)
{
    A.X = 2;
    a = new A { X = 3 };
}
```

最后，重要的是要理解 C# 继续对传递给方法的参数应用初始化要求。无论变量是按值还是按引用传递，在将其传递到方法之前必须先初始化。

> NOTE 在 C# 7 中，你也可以将 ref 关键字与局部变量以及方法的返回类型一起使用。此新功能将在第 17 章中讨论。

## out Parameters

如果方法返回一个值，方法通常声明返回类型并返回结果。如果要从方法返回多个值，可能是不同类型的值，该怎么办？有不同的选项可以做到这一点。一个选项是声明一个类和结构体，并定义所有应返回的信息作为此类型的成员。另一个选项是使用元组类型。元组将在第 13 章“使用 C# 进行函数式编程”中解释。第三个选项是使用 out 关键字。

让我们通过使用 Int32 类型定义的 Parse 方法来看一个示例。ReadLine 方法从用户输入中获取一个字符串。假设用户输入了一个数字，int.Parse 方法将字符串转换并返回数字（代码文件 OutKeywordSample/Program.cs）：

```csharp
string input = Console.ReadLine();
int result = int.Parse(input);
Console.WriteLine($"result: {result}");
```

但是，用户并不总是输入你希望他们输入的数据。如果用户没有输入数字，会引发异常。当然，可以捕获异常并相应地与用户合作，但对于“正常”情况来说，这样做不是个好主意。也许可以假设用户输入错误数据是“正常”情况。处理异常将在第 14 章“错误和异常”中介绍。

