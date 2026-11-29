

语法和语义差异列表（兼容性中断）可能支撑那些认为 Visual Basic.NET 是一种新语言的人的观点。然而，该语言的风格——缩进（包括下划线作为行延续字符）——非常具有 Visual Basic 风格。

Microsoft 和 C# 程序员经常将 C# 称为“.NET 的原生编程语言”。从技术角度看，C# 与 VB.NET 之间的大部分差异都是语法糖。Visual Basic 中很少有 C# 中找不到的功能：

- Visual Basic 通过 WithEvents 构造支持 IDE，以便程序员可以从“类名称”下拉列表中选择一个对象，然后从“声明”下拉列表中选择一个方法，以自动插入事件方法签名。

- C# 仅在 C# 4.0（随 Visual Studio 2010 发布）中引入了可选方法参数和命名参数，而 Visual Basic 从一开始就有此功能。

- With ... End With 构造允许使用非限定点引用对对象进行多个操作的封送处理。

- 内联日期声明可以使用 #12/31/2009# 语法。

- 接口成员实现可以映射到任何具有匹配签名的方法，而不仅仅是映射到与接口成员声明同名的方法。

## 类型系统

Visual Basic.NET 具有一个统一的类型系统，即 .NET Framework 中的 CTS。每种类型都有一个根祖先，即 System.Object。此类型系统将数据类型分为两类：

- 值类型 —— 这些是数据的简单聚合，其实例根本没有引用标识或引用比较语义。对值类型的操作是在实例中的实际数据上执行的。

- 引用类型 —— 这些具有引用标识的概念。引用类型的每个实例本质上与其他每个实例都不同，即使两个实例中的数据相同。

Visual Basic 中没有独立的全局变量或全局函数。所有方法和数据成员都必须在类型或模块内声明。以下“Hello, World”示例反映了这一事实：

```
Module ExampleModule
    Sub Main()
        Console.WriteLine("Hello, World")
    End Sub
End Module
```

Visual Basic 是类型安全的。隐式转换的集合取决于编译环境和 Option Strict 语句。如果使用严格语义（Option Strict On），则仅可隐式发生扩大转换。如果使用宽松语义（Option Strict Off，即默认设置），则所有扩大和缩小转换都可隐式发生。

该语言不支持多重继承。一个类只能有一个基类，但可以实现任意数量的接口。这是一个设计决定，旨在避免复杂性、避免依赖地狱，并简化整个 CTS 中的架构要求。

## 内存管理

该语言具有 `New` 运算符，用于从内存中分配类型实例。但是，它没有任何语句、函数或运算符来显式释放已分配的托管内存。相反，它会自动进行垃圾回收。`Garbage collection` 通过释放程序员释放不再需要的内存的责任来解决内存泄漏问题。它是一种非确定性机制。

Visual Basic 不允许直接使用 `pointers`。但是，引用类型在物理上使用指针作为其实现，并且只能用于引用其背后的对象。不可用指针运算。

Visual Basic 程序仍可以通过 `System.IntPtr` 类型（它在托管代码和非托管代码之间提供互操作性）来存储和比较指针，但 `IntPtr` 实例背后的对象和值不能被解引用。

## Visual Basic 2005 (8.0)

.NET 2.0 为 CTS 带来了重大变化。之前版本中真正缺失的 `generic types` 功能已添加到框架中，Visual Basic 语言也实现了此功能。Visual Basic 2005 中的大多数更改都与 `generic types` 相关。

然而，除了 `generic types` 之外，语言还根据社区反馈和经验添加了几个其他出色的功能，包括以下内容：

- 部分类型
- 可空类型
- 文档注释
- 运算符声明
- 新的无符号和有符号整数类型
- Using 构造

让我们深入了解这些功能的详细信息。

## 泛型类型

`Generic types` 允许你定义类型安全的数据结构，而无需绑定到实际数据类型。这会产生更高质量的代码，因为你可以重用数据处理算法，而无需重复类型特定的代码。

C++ 中有一个类似的概念，称为 `templates`，但 C++ 中的 `templates` 由编译器支持，而 .NET 泛型类型是在公共语言运行时 (CLR) 级别实现的。尽管有整本书专门介绍泛型，但本节仅提供简要概述，不做更深入的解释。

在泛型之前，CLR 从未提供过一种将常见行为封装到类型中的类型安全方式。例如，如果你想创建一个描述队列工作方式的行为，并打算同时将其用于 Integer 和你自己的 Transfer 类型，则必须创建一个变通方法。要么实现两个名为 IntegerQueue 和 TransferQueue 的独立类型，要么创建一个接受 System.Object 的单个 Queue 类型。第一种实现存在代码维护问题，而第二种实现则存在提供类型安全和性能的问题。

Visual Basic 中的泛型允许你在类型和方法定义中使用类型参数。这些定义称为开放类型定义，如以下示例所示：

```
Public Class Queue(Of T)
    Public Sub Enqueue(ByVal item As T)
        ' ...
    End Sub

    Public Function Dequeue() As T
        ' ...
    End Function

    Public ReadOnly Property IsEmpty() As Boolean
        Get
            ' ...
        End Get
    End Property
End Class
```

在此示例定义中，T 是类型参数。当需要为具体类型使用这些定义时，T 将被你打算使用的类型（连同 Queue 提供的行为）所替换：

```
Dim intQueue As Queue(Of Integer) = New Queue(Of Integer)
intQueue.Enqueue(42)
Dim transferQueue As Queue(Of Transfer) = New Queue(Of Transfer)
While Not transferQueue.IsEmpty
    Dim transfer = transferQueue.Dequeue()
    transfer.Process()
End While
```

将类型参数替换为具体类型的类型称为封闭类型。你不限于只使用一个类型参数；可以使用多个。例如，以下声明允许你定义链表中的一个节点，其中 K 表示用作节点键的类型，N 表示表示节点值的类型：

```
Public Class LinkedNode(Of K, N)
    ' ...
End Class
```

你还可以为类型添加类型参数约束，以将其限制为类型的子集。例如，当你仅允许值类型作为键，并希望确保节点元素可比较时，之前的类型定义可以这样约束：

```vb
Public Class LinkedNode(Of _
    K As Structure, _
    N As {IComparable(Of N), New})
    ...
End Class
```

有一种名为 New 的特殊类型约束，要求类型能够用于 New 表达式。还有两种特殊的类型约束，限制可用于满足约束的类型种类：

- Class 将类型参数限制为仅引用类型。
- Structure 将类型参数限制为仅值类型，但可空类型除外。

你可以使用开放类型或封闭类型将泛型类型用作基类型，如以下示例所示：

```vb
Public Class SortedNode(Of _
    K As Structure, _
    N As {IComparable(Of N), New})
    Inherits LinkedNode(Of K, N)
    ...
End Class

Public Class CodeNode(Of N As {IComparable(Of N), New})
    Inherits LinkedNode(Of Integer, N)
    ...
End Class

Public Class TransferNode
    Inherits LinkedNode(Of Integer, Transfer)
    ...
End Class
```

不仅类型，你还可以使用带有泛型的方法，如下所示：

```vb
Public Class MyUtilities
    Public Sub WriteToDebug(Of T)(ByVal item As T)
        ...
    End Sub
    Public Sub Serialize(Of T As ISerializable)(ByVal item As T)
        ...
    End Sub
End Class
```

即使是 Shared、MustOverride 和 Overridable 方法也可以利用泛型，如下所示：

```vb
Public MustInherit Class BaseClass
    Public Shared Sub WriteToDebug(Of T)(ByVal item As T)
        ...
    End Sub
    Public MustOverride Sub AbstractMethod(Of T)(ByVal item As T)
```

