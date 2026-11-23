
自然而然地，你可能会在任何本应构建普通集合类的地方创建泛型集合。更具体地说，任何你发现自己正在使用 Object 数据类型的时候，都应该考虑改用泛型。

## 使用泛型

.NET 基类库 (BCL) 中有许多泛型模板的示例。其中许多可以在 System.Collections.Generic 命名空间中找到，但其他一些则根据需要分散在 BCL 中。许多示例侧重于泛型集合类型，但这只是因为性能提升（归功于泛型）体现在这里。在大多数情况下，使用泛型更多是为了获得它们提供的强类型优势，而非性能提升。如前所述，任何你使用集合数据类型的时候，都应该考虑改用其泛型等价物。

字母通常写成类似 List(Of T) 的形式。在这种情况下，类型（或类）名称是 List。字母 T 是一个占位符，很像参数。它指示你必须在何处提供特定类型值来自定义泛型。例如，你可能使用 List(Of T) 泛型来声明一个变量：

```
Dim data As New List(Of Date)
```

在这种情况下，你指定类型参数 T 为 Date。通过提供此类型，你指定列表将仅包含 Date 类型的值。为了更清晰地说明，让我们将新的 List(Of T) 集合与旧的 ArrayList 类型进行对比。

当你使用 ArrayList 时，你使用的是一种可以同时存储多种类型值的集合：

```
Dim data As New ArrayList()
data.Add("Hello")
data.Add(5)
data.Add(New Customer())
```

此 ArrayList 是弱类型的，内部始终将值存储为 Object 类型。这非常灵活，但相对较慢，因为它是晚期绑定的。这意味着当你在运行时确定某事时，你正在绑定到该类型。当然，它提供了能够存储任何数据类型的优势，但缺点是你无法控制集合中实际存储的内容。

List(Of T) 泛型集合则截然不同。它根本不是一种类型；它只是一个模板。直到你使用模板声明变量时，才会创建一个类型：

```
Dim data As New Generic.List(Of Integer)
data.Add(5)
data.Add(New Customer()) ' throws an exception
data.Add("Hello") ' throws an exception
```

当你使用泛型声明变量时，必须提供新集合将持有的值的类型。结果是创建了一个新类型——在此例中，是一个只能持有 Integer 值的集合。

这里的关键是，这个新集合类型针对 Integer 值是强类型的。不仅其外部接口（例如其 Item 和 Add 方法）需要 Integer 值，其内部存储机制也仅适用于 Integer 类型。这意味着它不像 ArrayList 那样是晚期绑定的，而是早期绑定的。净效果是性能大幅提升，并伴随强类型带来的所有类型安全优势。

泛型很有用，因为它们通常比传统集合类提供更好的性能。在某些情况下，它们还可以让你免于编写代码，因为泛型模板可以提供代码复用，而传统类则不能。最后，与传统类相比，泛型有时可以提供更好的类型安全性，因为泛型会适应你所需的特定类型，而类通常不得不依赖于 Object 等更通用的类型。

泛型有两种形式：泛型类型和泛型方法。例如，List(Of T) 是一种泛型类型，因为它是一个定义完整类型或类的模板。相比之下，一些原本正常的类包含单个方法，这些方法只是方法模板，并在被调用时假定特定类型。我们将探讨这两种场景。

## 可空类型

除了可以显式检查 DBNull.Value 之外，Visual Basic 2005 还引入了创建可空值类型的功能。在后台，当使用此语法时，系统会创建一个引用类型，其中包含值类型将使用的相同数据。然后，你的代码可以在尝试将其设置为值类型变量之前检查可空类型的值。可空类型是使用泛型构建的。请注意，虽然 Visual Basic 中 null 的关键字是 Nothing，但在 Visual Basic 中讨论此类型支持 null 值也是常见的。

为保持一致性，让我们来看看可空类型的工作原理。当然，关键在于值类型不能设置为 null（即 Nothing）。这就是为什么可空类型不是值类型。以下语句展示了如何声明可空整数：

```
Dim intValue as Nullable(Of Integer)
Dim intValue2 as Integer?
```

intValue 和 intValue2 都表现得像整数变量，但它们实际上不是 Integer 类型。如前所述，语法基于泛型，但本质上你只是声明了一个 Nullable 类型的对象，并声明该对象实际上将保存整数数据。因此，以下两个赋值语句都是有效的：

然而，在某个时候，你将需要将 intValue 作为参数传递给方法，或者设置对象上的某个属性，该对象正在查找 Integer 类型的对象。因为 intValue 实际上是 Nullable 类型，所以它具有可空对象的属性。Nullable 类有两个感兴趣的属性，其中 intValue 是基础值。第一个是 Value 属性。这表示与此对象关联的基础值类型。在理想场景中，你只需使用 Nullable 对象的 Value 属性来分配给你的实际值类型整数，一切就都能正常工作。

不幸的是，可空类型的工作原理并非如此。如果 intValue.Value 属性包含 Nothing 并且你尝试对其进行赋值，则会引发异常。为了避免出现此异常，你始终需要检查可空类型的另一个属性：HasValue。HasValue 属性是一个布尔值，指示是否存在值；如果不存在，则不应引用基础值。以下代码示例展示了如何安全地使用可空类型：

```
Dim intValue as Nullable(Of Integer)
Dim int1 as Integer
If intValue.HasValue Then
    int1 = intValue.Value
End If
```

当然，你可以在前面的代码中添加 Else 语句，并使用 Integer.MinValue 或 Integer.MaxValue 作为指示原始值为 Nothing 的标志。这里的关键点是，可空类型使你能够轻松处理数据库中的可空列，但你仍然必须验证返回的是实际值还是 null。

## 泛型类型

现在你已经对泛型及其与常规类型的比较有了基本了解，让我们深入了解一些更多细节。为此，你将使用 .NET Framework 提供的一些其他泛型类型。泛型类型是定义完整类、结构或接口的模板。当你想要使用此类泛型时，你使用泛型类型声明变量，提供用于创建变量实际类型的实际类型（或类型）。

### 基本用法

首先，考虑 Dictionary(Of K, T) 泛型。这与前面讨论的 List(Of T) 非常相似，但此泛型要求你定义键数据和要存储的值的类型。当你将变量声明为 Dictionary(Of K, T) 时，创建的新 Dictionary 类型仅接受一种类型的键和另一种类型的值。

将以下方法添加到 VBPro_VS2010 示例项目中，并从 ButtonTest_Click 事件处理程序调用它：

```vb
Private Sub SampleDict1()
    Dim data As New Generic.Dictionary(Of Integer, String)
    data.Add(5, "Bill")
    data.Add(1, "Jonathan")
    For Each Item As KeyValuePair(Of Integer, String) In data
        TextBoxOutput.AppendText("Data: " & Item.Key & ", " &
        Item.Value)
        TextBoxOutput.AppendText(Environment.NewLine)
    Next
    TextBoxOutput.AppendText(Environment.NewLine)
End Sub
```

输入时，请注意 Add 方法上的 IntelliSense 信息。注意键和值参数如何根据 data 变量声明中提供的特定类型进行强类型化。在相同的代码中，你可以创建另一种类型的 Dictionary：

```vb
Private Sub SampleDict1()
    Dim data As New Generic.Dictionary(Of Guid, Date)
    data.Add(5, "Bill")
    data.Add(1, "Jonathan")
    For Each Item As KeyValuePair(Of Integer, String) In data
        TextBoxOutput.AppendText("Data: " & Item.Key & ", " &
        Item.Value)
        TextBoxOutput.AppendText(Environment.NewLine)
    Next
    TextBoxOutput.AppendText(Environment.NewLine)
    info.Add(Guid.NewGuid, Now)
    For Each Item As KeyValuePair(Of Guid, Date) In info
        TextBoxOutput.AppendText("Info: " & Item.Key.ToString &
        ", " & Item.Value)
        TextBoxOutput.AppendText(Environment.NewLine)
    Next
    TextBoxOutput.AppendText(Environment.NewLine)
End Sub
```

此代码包含两种完全不同的类型。两者都具有 Dictionary 的行为，但它们不可互换，因为它们已被创建为不同的类型。

泛型类型也可用作参数和返回类型。例如，将以下方法添加到 Form1：

```vb
Private Function LoadData() As Generic.Dictionary(Of Integer, String)
    Dim data As New Generic.Dictionary(Of Integer, String)
    data.Add(5, "William")
    data.Add(1, "Jonathan")
    Return data
End Function
```
