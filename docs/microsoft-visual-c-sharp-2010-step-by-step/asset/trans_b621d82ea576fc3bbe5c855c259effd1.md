

## 理解转换运算符

有时您需要将一种类型的表达式转换为另一种类型。例如，下面的方法声明了一个单个 double 参数：

```csharp
class Example
{
    public static void MyDoubleMethod(double parameter)
    {
        ...
    }
}
```

您可能合理地期望，调用 MyDoubleMethod 时只能使用 double 类型的值作为参数，但事实并非如此。C# 编译器也允许使用非 double 类型的参数调用 MyDoubleMethod，但前提是该值可以转换为 double。例如，您可以提供一个 int 参数。在这种情况下，编译器会生成代码，在调用方法时将参数从 int 转换为 double。

### 提供内置转换

内置类型具有一些内置转换。例如，如前所述，int 可以隐式转换为 double。隐式转换不需要特殊语法，并且永远不会抛出异常：

```csharp
Example.MyDoubleMethod(42); // implicit int-to-double conversion
```

隐式转换有时也称为扩大转换，因为结果比原始值更宽——它至少包含与原始值一样多的信息，且不会丢失任何信息。

另一方面，double 不能隐式转换为 int：

```csharp
class Example
{
    public static void MyIntMethod(int parameter)
    {
        ...
    }
}
...
... MyIntMethod(42.0); // compile-time error
```

当将 double 转换为 int 时，存在丢失信息的风险，因此转换不会自动执行。（考虑一下如果 MyIntMethod 的参数是 42.5 会发生什么——应该如何转换？）double 可以转换为 int，但转换需要显式表示法（强制转换）：

```csharp
Example.MyIntMethod((int)42.0);
```

显式转换有时也称为 _收窄转换_，因为结果比原始值更窄（即，它可能包含较少的信息）并且可能抛出 _OverflowException_。C# 允许您为自定义用户定义类型提供转换运算符，以控制将值转换为其他类型是否合理，以及这些转换是隐式还是显式。

### 实现用户定义的转换运算符

声明用户定义转换运算符的语法与声明重载运算符的语法类似。转换运算符必须是 `public`，并且也必须是 `static`。下面是一个转换运算符，它允许 `Hour` 对象隐式转换为 `int`：

```csharp
struct Hour
{
    ...
    public static implicit operator int (Hour from)
    {
        return this.value;
    }

    private int value;
}
```

正在转换的源类型声明为单个参数（在此例中为 `Hour`），正在转换的目标类型声明为关键字 `operator` 后面的类型名（在此例中为 `int`）。在关键字 `operator` 之前不指定返回类型。

在声明自己的转换运算符时，必须指定它们是隐式转换运算符还是显式转换运算符。为此，请使用 `implicit` 和 `explicit` 关键字。例如，前面提到的 `Hour` 到 `int` 转换运算符是隐式的，这意味着 C# 编译器可以隐式使用它（而不需要强制转换）：

```csharp
class Example
{
    public static void MyOtherMethod(int parameter) { ... }
    public static void Main()
    {
        Hour lunch = new Hour(12);
        Example.MyOtherMethod(lunch); // implicit Hour to int conversion
    }
}
```

如果转换运算符被声明为 `explicit`，则前面的示例将无法编译，因为显式转换运算符需要显式强制转换：

```csharp
Example.MyOtherMethod((int)lunch); // explicit Hour to int conversion
```

### 重新探讨创建对称运算符

转换运算符为您提供了解决提供对称运算符问题的替代方法。例如，与如前面所示为 Hour 结构提供三个版本的 operator+（Hour + Hour、Hour + int 和 int + Hour）不同，您可以提供一个版本的 operator+（接受两个 Hour 参数）和一个隐式 int 到 Hour 转换，如下所示：

```csharp
struct Hour
{
    public Hour(int initialValue)
    {
        this.value = initialValue;
    }

    public static Hour operator +(Hour lhs, Hour rhs)
    {
        return new Hour(lhs.value + rhs.value);
    }

    public static implicit operator Hour(int from)
    {
        return new Hour (from);
    }

    ...
    private int value;
}
```

如果将 Hour 与 int 相加（无论顺序如何），C# 编译器会自动将 int 转换为 Hour，然后使用两个 Hour 参数调用 operator+：

```csharp
void Example(Hour a, int b)
{
    Hour eg1 = a + b; // b converted to an Hour
    Hour eg2 = b + a; // b converted to an Hour
}
```

### 编写转换运算符

在以下练习中，您将向 Complex 类添加更多运算符。您将从编写一对转换运算符开始，这些运算符在 int 类型和 Complex 类型之间进行转换。将 int 转换为 Complex 对象始终是安全的过程，并且永远不会丢失信息（因为 int 实际上只是没有虚部的复数）。因此，您将实现此操作作为隐式转换运算符。然而，反之则不成立，要将 Complex 对象转换为 int，您必须丢弃虚部。因此，您将实现此转换运算符为显式。

### 实现转换运算符

- 1. 返回 Visual Studio 2010，在“代码和文本编辑器”窗口中显示 Complex.cs 文件。向 Complex 类添加下一行所示的粗体构造函数。此构造函数接受一个 int 参数，并使用它来初始化 Real 属性。虚部属性设置为 0。

```csharp
class Complex
{
    ...
    public Complex(int real)
    {
        this.Real = real;
        this.Imaginary = 0;
    }
    ...
}
```

- 2. 向 Complex 类添加以下隐式转换运算符。此运算符通过使用您在上一步中创建的构造函数返回 Complex 类的新实例，从 int 转换为 Complex 对象。

```csharp
class Complex
{
    ...
    public static implicit operator Complex(int from)
    {
        return new Complex(from);
    }
    ...
}
```

- 3. 向 Complex 类添加下一行所示的显式转换运算符。此运算符接受一个 Complex 对象并返回 Real 属性的值。此转换会丢弃复数的虚部。

```csharp
class Complex
{
    ...
    public static explicit operator int(Complex from)
    {
        return from.Real;
    }
}
```

- 4. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。将以下代码添加到 DoWork 方法的末尾：

```csharp
static void DoWork()
{
    ...
    Console.WriteLine("Current value of temp is {0}", temp);
    if (temp == 2)
    {
        Console.WriteLine("Comparison after conversion: temp == 2");
    }
    else
    {
        Console.WriteLine("Comparison after conversion: temp != 2");
    }
    temp += 2;
    Console.WriteLine("Value after adding 2: temp = {0}", temp);
}
```

这些语句测试将 int 转换为 Complex 对象的隐式运算符。if 语句将 Complex 对象与 int 进行比较。编译器生成代码，先将 int 转换为 Complex 对象，然后调用 Complex 类的 == 运算符。向 temp 变量添加 2 的语句将 int 值 2 转换为 Complex 对象，然后使用 Complex 类的 + 运算符。

- 5. 将以下语句添加到 DoWork 方法的末尾：

```csharp
static void DoWork()
{
    ...
    int tempInt = temp;
    Console.WriteLine("Int value after conversion: tempInt = {0}", tempInt);
}
```

第一条语句尝试将 Complex 对象赋值给 int 变量。

