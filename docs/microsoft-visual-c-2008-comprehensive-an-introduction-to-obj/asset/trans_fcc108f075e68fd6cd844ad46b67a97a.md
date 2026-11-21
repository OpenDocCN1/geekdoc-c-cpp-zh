

## 两个真相和一个谎言：使用多个类型参数

- 类型参数用于方法的第一个参数；其他参数和返回类型必须以非泛型方式指定。
- 只能在类型参数列表中声明一次类型参数，但该类型参数可以在方法的参数列表中出现任意多次。
- 可以声明多个类型参数来表示同一方法中的不同类型。

*最后一条陈述是错误的。类型参数可用于方法的返回类型以及任意数量的局部变量。*

## 重载泛型方法

与其他方法一样，泛型方法也可以重载。图 20-13 包含重载的 Display() 方法。第一个版本接受一个参数，第二个版本接受两个参数。图 20-14 显示输出。

```csharp
using System;
public class OverloadedDemo
{
    public static void Main()
    {
        Student stu = new Student(123, "Carmen");
        Student stu2 = new Student(234, "Robin");
        Display(stu);
        Display(stu, stu2);
        Display(45);
        Display(56, 67);
    }
    public static void Display<T>(T first)
    {
        Console.WriteLine("First is {0}; there is no second", first);
    }
    public static void Display<T>(T first, T second)
    {
        Console.WriteLine("First is {0}, and second is {1}",
            first, second);
    }
}
```

图 20-13 OverloadedDemo 类

![](img/eb7f478c8faf5839c481ed4df6f56c8b_923_0.png)

图 20-14 OverloadedDemo 程序的输出

在程序中创建多个泛型方法时，可以重用类型参数名称。例如，有两个方法都使用 T 作为泛型参数类型是可以的。但是，在不同方法中为类型使用不同标识符也是可以的。

注意 你在第 6 章中了解过歧义方法调用。

重载泛型方法时，存在创建歧义方法调用的风险，就像重载非泛型方法时一样。例如，以下两个方法标头不能在程序中共存：

```csharp
public static void Display<T>(T first, T second)
public static void Display<T, U>(T first, U second)
```

例如，如果用两个整数参数调用 Display()，则两个版本的 Display() 都不是更好的匹配。调用将在以下方法之间产生歧义：

```csharp
Display<int>(int, int)
Display<int, int>(int, int)
```

但是，可以用非泛型方法重载泛型方法，即使它们具有相同数量的参数。例如，可以在程序中包含以下两个方法声明：

```csharp
public static void Display(int first, int second)
public static void Display<T>(T first, T second)
```

提示 你的学生磁盘中名为 OverloadedDemo2.cs 的程序证明，使用两个整数作为参数调用 Display() 会使用第一个版本的方法。其他调用使用第二个版本。

当使用两个整数参数调用 Display() 方法时，第一个版本是更好的匹配，因为它明确将所需参数定义为 int；当使用任何其他类型的参数调用 Display() 时，第二个版本是更好的匹配。

- 只要每个版本使用不同的类型参数名称，泛型方法就可以重载。
- 重载泛型方法时，存在创建歧义方法调用的风险，就像重载非泛型方法时一样。
- 可以用非泛型方法重载泛型方法，即使它们具有相同数量的参数。

## 了解类型约束的必要性及其使用方法

假设你想创建一个名为 FindLargest() 的泛型方法，用于查找三个值中的最大值。你可能会先像图 20-15 所示那样编写整数版本。该方法接受三个整数参数。如果第一个大于第二个，则第一个存储在名为 largest 的变量中；否则，存储第二个。然后，如果第三个参数大于 largest，则其值替换 largest 中存储的值。

```csharp
public static int FindLargest(int val1, int val2, int val3)
{
   int largest;
   if(val1 > val2)
      largest = val1;
   else
      largest = val2;
   if(val3 > largest)
      largest = val3;
   return largest;
}
```

图 20-15 比较三个 int 的 FindLargest() 方法

在编写一个使用三个整数参数调用 FindLargest() 方法并验证显示最大值的程序来测试该方法后，你可能希望将该方法泛化以接受任何参数类型。你可以将所有 int 实例替换为泛型类型，如图 20-16 所示。虽然这种方法看起来合理，但图 20-16 中的方法无法编译。图 20-17 显示编译器错误消息。

```csharp
public static T FindLargest<T>(T val1, T val2, T val3)
{
    T largest;
    if(val1 > val2)
        largest = val1;
    else
        largest = val2;
    if(val3 > largest)
        largest = val3;
    return largest;
}

>>>DON'T DO IT
This program does not compile
because it requires a type constraint.
```

图 20-16 参数化不正确的 FindLargest() 方法

```
C:\C#\Chapter.20\cs> FindLargestDemo.cs
Microsoft (R) Visual C# 2008 Compiler version 3.5.21022.8
for Microsoft (R) .NET Framework version 3.5
Copyright (C) Microsoft Corporation. All rights reserved.

FindLargestDemo.cs(12,10): error CS0019: Operator '>' cannot be applied to
operands of type 'T' and 'T'
FindLargestDemo.cs(16,10): error CS0019: Operator '>' cannot be applied to
operands of type 'T' and 'T'

C:\C#\Chapter.20>
```

图 20-17 由图 20-16 方法生成的错误消息

图 20-17 中的错误消息表明，大于运算符不能应用于类型 T 的对象。实际上，如果 T 代表 int 或 double 或另一种数值类型，则可以应用该运算符，但编译器不会假设你只会使用 > 为其定义了操作的数据类型。除非方法中的每个操作都可以在任何数据类型上执行，否则该方法将无法编译。

## 实现 IComparable 并使用 CompareTo()

要编写泛型 FindLargest() 方法，就要避免在代码中使用大于号。比较任何数据类型的两个对象的另一种方法是使用 CompareTo() 方法来比较对象。在第 8 章中，你了解到当类实现接口时，该类必须包含接口中定义的方法的特定版本。换句话说，实现接口提供了一个保证，即类将包含特定方法。当类实现 `IComparable<T>` 接口时，它必须包含 `CompareTo()` 方法。与简单数据类型（如 `Int32` 和 `Double`）对应的结构都实现了此接口。例如，两个整数 `x` 和 `y` 可以使用以下表达式进行比较：

```csharp
x.CompareTo(y)
```

注意 你最初在第 2 章了解 `CompareTo()` 方法，在第 7 章了解 `IComparable` 接口。你在第 8 章编写自己的接口。

在此表达式中，`x` 和 `y` 可以使用 `CompareTo()` 方法，因为它们被隐式提升为其结构类型（`Int32`），而该类型实现了 `IComparable<T>` 接口。`CompareTo()` 方法返回以下内容：

- 当 `x` 和 `y` 相等时为 0
- 当 `x` 小于 `y` 时为负数
- 当 `x` 大于 `y` 时为正数

当创建实现 `IComparable<T>` 的类时，必须声明遵循相同模型的 `CompareTo()` 方法。例如，图 20-18 包含实现 `IComparable` 的 `Student` 类。此类与早期的 `Student` 类（在图 20-4 中）在阴影区域有所不同：

- `IComparable` 接口列在类标头中。它表示一个 `Student` 可以与另一个 `Student` 进行比较。
- `CompareTo()` 方法的实现会返回 0、1 或 -1，具体取决于用于调用该方法的 `Student` 对象的 `IDNumber` 是等于、大于还是小于将作为 `CompareTo()` 方法参数的 `Student`。根据 ID 号比较 `Student` 是程序员的选择；创建学生类时，你可能会决定 `Student` 应根据其名称或 `Student` 对象包含的其他字段进行比较。对于泛型方法的工作，`Student` 如何比较并不重要；重要的是它们使用遵循通常格式的 `CompareTo()` 方法进行比较。

