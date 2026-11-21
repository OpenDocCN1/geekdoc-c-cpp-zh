

c.
```
class Square : Polygon
{
    public virtual void Draw()
    {
        // additional code ...
    }
}
```

d.
```
class Square : Polygon
{
    public static void Draw()
    {
        // additional code ...
    }
}
```

8. 你正在创建一个名为 Rectangle 的新类。你编写了以下代码：

```
class Rectangle : IComparable
{
    public double Length { get; set; }
    public double Width { get; set; }

    public double GetArea()
    {
        return Length * Width;
    }

    public int CompareTo(object obj)
    {
        // to be completed
    }
}
```

你需要完成 CompareTo 方法的定义，以便能够比较 Rectangle 对象。你应该编写以下哪段代码？

- a.
```
public int CompareTo(object obj)
{
    Rectangle target = (Rectangle)obj;
    double diff = this.GetArea() - target.GetArea();

    if (diff == 0)
        return 0;
    else if (diff > 0)
        return 1;
    else return -1;
}
```

- b.
```
public int CompareTo(object obj)
{
    Rectangle target = (Rectangle)obj;
    double diff = this.GetArea() - target.GetArea();
    if (diff == 0)
        return 1;
    else if (diff > 0)
        return -1;
    else return 0;
}
```

- c.
```
public int CompareTo(object obj)
{
    Rectangle target = (Rectangle)obj;
    if (this == target)
        return 0;
    else if (this > target)
        return 1;
    else return -1;
}
```

- d.
```
public int CompareTo(object obj)
{
    Rectangle target = (Rectangle)obj;
    if (this == target)
        return 1;
    else if (this > target)
        return -1;
    else return 0;
}
```

9. 你正在为一个名为 Process 的新方法编写代码：

```
void Process(object o)
{
}
```

该代码接收一个 object 类型的参数。你需要将此对象转换为 Rectangle 类型。有时，传递给该方法的 o 的值可能不是有效的 Rectangle 值。你需要确保在进行转换时，代码不会生成任何 System.InvalidCastException 错误。你应该在 Process 方法内使用以下哪行代码？

- a. Rectangle r = (Rectangle) o;
- b. Rectangle r = o as Rectangle;
- c. Rectangle r = o is Rectangle;
- d. Rectangle r = (o != null) ? o as Rectangle : (Rectangle) o;

10. 以下哪个 C# 功能用于组织代码并创建全局唯一的类型？

- a. assembly
- b. namespace
- c. class
- d. data type

## 能力评估

### 项目 1-1：创建属性

你需要创建一个名为 Product 的类，用于表示产品。该类具有一个名为 Name 的单个属性。Product 类的用户应该能够获取以及设置 Name 属性的值。Product 类的用户不应该能够访问 Product 类的任何其他数据成员。你应该如何实现这一点？

### 项目 1-2：创建类库

你正在开发一个复杂会计系统的组件。你需要开发两个类：Payable 和 Receivable。这两个类都属于 CompanyA.Accounting 命名空间。但是，应该可以单独部署每个类。换句话说，如果你只需要 Payable 类的代码，就不应该被要求同时打包 Receivable 类的代码。你应该如何实现这一点？

## 熟练度评估

### 项目 1-3：重写 ToString 方法

你正在为 ProductEx 类编写代码。ProductEx 类包含产品的名称和价格。你需要重写基类 (System.Object) 的 ToString 方法，以向调用代码提供有关 ProductEx 类对象的信息。为了满足此要求，你需要编写什么代码？

### 项目 1-4：使用虚方法

你正在为 Order 类编写代码。Order 类包含一个名为 CalculateDiscount 的方法，该方法返回 decimal 类型。Order 类的用户应该能够扩展 Order 类的行为，并且在扩展时，用户应该能够重写 CalculateDiscount 的行为以更改折扣的计算方式。为了满足此要求，你应该为 Order 类编写什么代码？

## 考试目标矩阵

| 技能/概念 | MTA 考试目标 | MTA 考试目标编号 |
|---|---|---|
| 在 .NET 环境中理解和使用不同的数据类型 | 理解和使用 .NET Framework 中的不同数据类型。 | 2.5 |
| 理解数组和集合 | 理解和使用 .NET Framework 中的不同数据类型。 | 2.5 |
| 理解泛型 | 理解泛型。 | 2.6 |

## 关键术语

- array
- boxing
- collection classes
- constraints
- contravariance
- covariance
- data type
- generics
- generic collection
- intrinsic data types
- memory safety
- reference types
- strongly typed language
- struct
- two-dimensional array
- value types
- verifiability
- unboxing

你是 Northwind 公司的一名软件开发人员。你作为团队的一员开发计算机程序，以解决复杂的业务问题。你编写的几乎所有程序都处理数据。要在工作中有效，你需要知道可以在程序中使用的各种数据类型。你需要了解数据在内存中如何存储以及值类型和引用类型之间的区别。你经常需要处理一组数据，例如订单、项目和客户。你需要知道如何使用集合类来处理此类数据。

## 在 .NET 环境中理解和使用不同的数据类型

数据类型指定了你在程序中使用的数据类型。数据类型定义了存储数据所需的内存大小以及可以对数据执行的操作类型。

### 认证就绪

数据类型在 .NET Framework 中的作用是什么？
2.5

C# 程序中的每个值都有一个数据类型。数据类型不仅指定值所代表的数据类型，还指定允许对值执行的操作类型以及值在计算机内存中如何存储。

C# 提供了一组内置数据类型，也称为固有数据类型。此外，你还可以使用 struct、class、interface 或 enum 等关键字创建自己的自定义类型。.NET Framework 还作为其类库的一部分提供了一大批复杂的预定义数据类型。在 C# 程序中，根据你的具体要求，你可以使用这些可用数据类型中的任何一种，或定义自己的新自定义数据类型。

C# 是一种强类型语言。这意味着变量、常量、文本值、方法返回值和参数的数据类型必须在编译时已知。编译器使用数据类型来确保代码中执行的所有操作都是类型安全的。类型安全确保程序从内存位置读取或写入正确数量的字节。如果缺乏类型安全，程序可能会从分配给整数的内存位置读取浮点数，从而导致不可预测的结果。例如，如果你声明两个 int 类型的变量，编译器将允许你对变量执行减法操作。但是，如果变量是 string 类型，并且你尝试执行减法，编译器将生成错误，因为减法操作在两个字符串之间未定义。

## 理解固有数据类型

固有数据类型是编程语言直接内置支持的原始数据类型。

C# 提供了几种可在程序中使用的内置数据类型。表 2-1 列出了 C# 中可用的固有数据类型及其等效的 .NET Framework 类型和该类型表示的值范围。

同样，如表 2-1 所示，C# 固有数据类型直接对应 .NET Framework 中的特定数据类型。如你将在课程 4 中更详细地了解，.NET Framework 语言编译器（例如 C# 编译器）将程序编译为支持公共类型系统 (CTS) 的公共中间语言 (CIL) 代码。这意味着 C# 提供的每个数据类型只是围绕 .NET Framework 定义的基本数据类型的包装器。当程序编译时，类型信息作为元数据存储到可执行文件中。当程序执行时，运行时使用元数据中存储的类型信息，在为变量和其他数据项分配和回收内存时提供类型检查。

你为程序中声明的变量和常量指定数据类型，如以下示例所示：

```
// variables
int number = 12;
string name = "Anders";
// constants
const int radius = 10;
const double pi = 3.141;
// as return values and parameters.
long AddNumbers(int first, int second)
{
    long result = first + second;
    return result;
}
```

