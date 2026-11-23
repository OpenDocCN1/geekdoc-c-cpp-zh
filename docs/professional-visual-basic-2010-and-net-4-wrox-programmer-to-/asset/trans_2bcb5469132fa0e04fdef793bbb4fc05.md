

注意，`Inherits` 语句不仅引用 `GenericBase`，还为泛型类型的类型参数提供了特定类型。每当你使用泛型类时，都必须为类型参数提供值，这也不例外。这意味着你的新 `Subclass` 实际上继承自 `GenericBase` 的一个特定实例，其中 `T` 的类型为 `Integer`。

最后，你还可以让泛型类继承自其他泛型类。例如，你可以创建一个继承自 `GenericBase` 类的泛型类：

```
Public Class GenericSubclass(Of T)
    Inherits GenericBase(Of Integer)
End Class
```

与前面的示例一样，这个新类继承自 `GenericBase` 的一个实例，其中 `T` 的类型为 `Integer`。

事情可能会变得更加有趣。事实证明，你可以使用类型参数来指定其他类型参数的类型。例如，你可以这样修改 `GenericSubclass`：

```
Public Class GenericSubclass(Of V)
    Inherits GenericBase(Of V)
End Class
```

请注意，你正在指定 `GenericBase` 的类型参数为 `V` —— 这是调用者在声明 `GenericSubclass` 类型的变量时提供的类型。因此，如果调用者使用创建 `GenericSubclass(Of String)` 类型对象的声明，那么 `V` 的类型为 `String`。这意味着 `GenericSubclass` 现在继承自 `GenericBase` 的一个实例，其中其 `T` 参数的类型也是 `String`。关键在于，类型会从子类流向基类。如果这还不够复杂，对于那些想了解这种逻辑可能变得多么绕的人来说，请考虑以下类定义：

```
Public Class GenericSubclass(Of V)
    Inherits GenericBase(Of GenericSubclass(Of V))
End Class
```

在这种情况下，`GenericSubclass` 继承自 `GenericBase`，其中 `GenericBase` 中的 `T` 类型实际上基于 `GenericSubclass` 类型的声明实例。调用者可以使用以下简单声明创建这样的实例：

```
Dim obj As GenericSubclass(Of Date)
```

在这种情况下，`GenericSubclass` 类型的 `V` 为 `Date` 类型。它还继承自 `GenericBase`，其中 `T` 的类型为 `GenericSubclass(Of Date)`。

这种复杂的关系通常没有用处，事实上它们往往适得其反，使代码难以跟踪和调试。重点在于，认识到类型如何在泛型模板中流动非常重要，尤其是涉及继承时。

## 结构

你也可以定义泛型 `Structure` 类型。基本规则和概念与定义泛型类相同，如下所示：

```
Public Structure MyCoolStructure(Of T)
    Public Value As T
End Structure
```

与泛型类一样，类型参数表示由 `Structure` 的实际代码用户提供的真实类型。因此，在结构中看到的任何 `T` 都将被替换为 `String` 或 `Integer` 等真实类型。

代码可以以类似于使用泛型类的方式使用 `Structure`：

```
Dim data As MyCoolStructure(Of Guid)
```

声明变量时，将根据提供的类型参数创建 `Structure` 的实例。在此示例中，已创建一个持有 `Guid` 对象的 `MyCoolStructure` 实例。

## 接口

最后，你可以定义泛型接口类型。泛型接口与泛型类或结构略有不同，因为它们在使用时由其他类型实现。你可以使用与类和结构相同的语法创建泛型接口：

```
Public Interface ICoolInterface(Of T)
    Sub DoWork(ByVal data As T)
    Function GetAnswer() As T
End Interface
```

然后，接口可以在另一个类型中使用。例如，你可以在类中实现该接口：

```
Public Class ARegularClass
    Implements ICoolInterface(Of String)
    Public Sub DoWork(ByVal data As String) _
        Implements ICoolInterface(Of String).DoWork
    End Sub
    Public Function GetAnswer() As String _
        Implements ICoolInterface(Of String).GetAnswer
    End Function
End Class
```

请注意，你在 Implements 语句和每个方法的 Implements 子句中为类型参数提供了真实类型。在每种情况下，你都在指定 ICoolInterface 的一个特定实例——即处理 String 数据类型的实例。

与类和结构一样，接口可以声明多个类型参数。这些类型参数值可以用于替换任何 Sub、Function、Property 或 Event 声明中的普通类型（例如 String 或 Date）。

## 泛型方法

你已经见过使用 T 或 V 等类型参数声明的方法示例。虽然这些是泛型方法的示例，但它们包含在更广泛的泛型类型中，例如类、结构或接口。

还可以在普通类、结构、接口或模块中创建泛型方法。在这种情况下，类型参数不是在类、结构或接口上指定，而是直接在方法本身上指定。

例如，你可以这样声明一个用于比较相等性的泛型方法：

```
Public Module Comparisons
    Public Function AreEqual(Of T)(ByVal a As T, ByVal b As T) As Boolean
        Return a.Equals(b)
    End Function
End Module
```

在此示例中，AreEqual 方法包含在模块内，但也同样可以包含在类或结构中。请注意，该方法接受两组参数。第一组参数是类型参数——在此示例中，仅为 T。第二组参数由方法通常接受的普通参数组成。在此示例中，普通参数的类型由类型参数 T 定义。

与泛型类一样，在编写泛型方法代码时，重要的是要记住类型参数被视为 System.Object 类型。这严重限制了你可以对使用类型参数声明的参数或变量执行的操作。具体来说，你可以执行赋值并调用所有 System.Object 变量共有的各种方法。

稍后你将了解约束，约束使你能够限制可以分配给类型参数的类型，并扩展可以对这些类型的参数和变量执行的操作。

与泛型类型一样，泛型方法可以接受多个类型参数：

```
Public Class Comparisons
    Public Function AreEqual(Of T, R)(ByVal a As Integer, ByVal b As T) As R
        ' Implementation code here
    End Function
End Class
```

在此示例中，该方法包含在类中，而不是模块中。请注意，它接受两个类型参数 T 和 R。返回类型设置为类型 R，而第二个参数的类型为 T。另外，请看第一个参数，它是常规类型。这说明了如何在方法参数列表和返回类型中混合常规类型和泛型类型参数，并由此在方法代码体内进行混合。

## 约束

至此，你已经学习了如何创建和使用泛型类型和方法，但到目前为止，在创建泛型类型或方法模板时，你能做的事情存在严重限制。这是因为编译器在模板代码中将任何类型参数视为 System.Object 类型。结果是，你可以赋值并调用所有 System.Object 实例共有的各种方法，但除此之外别无他法。在许多情况下，这过于限制，无法实用。

约束提供了解决方案，同时也提供了一种控制机制。约束使你能够指定关于运行时可用于替换类型参数的类型的规则。使用约束，你可以确保类型参数是 Class 或 Structure，或者它实现某个接口或继承自某个基类。

约束不仅使你能够限制可用的类型，还为 Visual Basic 编译器提供了宝贵的信息。例如，如果编译器知道类型参数必须始终实现给定接口，那么编译器将允许你在模板代码中调用该接口上的方法。

## 类型约束

最常见的约束类型是类型约束。类型约束将类型参数限制为特定类的子类或实现特定接口。此思路可用于增强 SingleLinkedList，以便在添加项目时对其进行排序。创建名为 ComparableLinkedList 的类副本，更改类本身的声明以添加 IComparable 约束：

```
Public Class SingleLinkedList(Of ValueType As IComparable)
```

做出此更改后，ValueType 不仅保证等效于 System.Object，还保证具有 IComparable 接口上定义的所有方法。

这意味着在 Add 方法中，你可以使用 IComparable 接口中的任何方法（以及 System.Object 中的方法）。结果是，你可以安全地调用 IComparable 接口上定义的 CompareTo 方法，因为编译器知道任何 ValueType 类型的变量都将实现 IComparable。使用以下实现更新原始 Add 方法：

```
Public Sub Add(ByVal value As ValueType)
    If mhead Is Nothing Then
        ' List was empty, just store the value.
        mhead = New Node(value, mhead)
    Else
        Dim current As Node = mhead
        Dim previous As Node = Nothing
        While current IsNot Nothing
            If current.Value.CompareTo(value) > 0 Then
                ' If this is the head of the list
                ' then we are adding at the start
                mhead = New Node(value, mhead)
