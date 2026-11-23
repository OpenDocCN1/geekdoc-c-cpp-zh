

## 向 XML 文档写入

除了从 XML 文档读取之外，你也可以同样轻松地向文档写入。例如，如果你想更改 hamlet 文件中第一个玩家的名称，可以使用这里的代码来完成该任务：

```
Module Module1
    Sub Main()
        Dim xdoc As XDocument = XDocument.Load("hamlet.xml")
        xdoc.Element("PLAY").Element("PERSONA")._
            Element("PERSONA").SetValue("Foo deBar, King of Denmark")
        Console.WriteLine(xdoc.Element("PLAY")._
            Element("PERSONA").Element("PERSONA").Value)
        Console.ReadLine()
    End Sub
End Module
```

代码片段来自 LinqWrite

在这种情况下，<PERSONA> 元素的第一个实例被使用 Element 对象的 SetValue 方法覆盖为 Foo deBar, King of Denmark 的值。调用 SetValue 并将值应用到 XML 文档后，值会使用与之前相同的方法检索。运行这段代码，你确实可以看到第一个 <PERSONA> 元素的值已更改。

更改文档的另一种方法（在此示例中是向其中添加项）是创建你想要的元素作为 XElement 对象，然后将它们添加到文档中：

```
Module Module1
    Sub Main()
        Dim xdoc As XDocument = XDocument.Load("hamlet.xml")
        Dim xe As XElement = New XElement("PERSONA"), _
            "Foo deBar, King of Denmark")
        xdoc.Element("PLAY").Element("PERSONA").Add(xe)
        Dim query = From people In xdoc.Descendants("PERSONA") _
            Select people.Value
        Console.WriteLine("{0} players Found", query.Count())
        For Each item In query
            Console.WriteLine(item)
        Next
        Console.ReadLine()
    End Sub
End Module
```

代码片段来自 LinqAdd

在这种情况下，创建了一个名为 xe 的 XElement 对象。xe 的构造会给你以下 XML 输出：

```
<PERSONA>Foo deBar, King of Denmark</PERSONA>
```

然后，使用 XDocument 对象的 Element().Add 方法，你可以添加创建的元素：

```
xdoc.Element("PLAY").Element("PERSONA").Add(xe)
```

接下来，查询所有玩家，你会发现现在不是之前的 26 个，而是 27 个，新的一个在列表底部。除了 Add，你还可以使用 AddFirst，它正好做这件事——将玩家添加到列表开头而不是末尾（后者是默认行为）。

## Visual Basic 中的 Lambda 表达式

虽然这并非专门的 XML 功能，但 Visual Basic 包含对 Lambda 表达式的支持。在处理 XML 或其他需要反复执行某个函数的代码时，这些表达式非常实用。

乍一看，Lambda 表达式与函数相似。你使用 System.Func 泛型声明它们，然后根据需要执行：

```
Dim Square As Func(Of Integer, Integer) =
    Function(x As Integer) x ^ 2
Dim value As Integer = 42
Console.WriteLine(Square(value))
```

此示例创建一个名为 Square 的新 Lambda，它只是对整数求平方。该表达式接受一个 Integer，并返回一个 Integer。还有其他适用于多种参数和返回值组合的 Func 泛型可用。Function 关键字用于定义表达式（如你稍后将看到，现在也有 Sub 关键字）。

在前面的示例中，实际函数是在 Function 关键字之后的一行中编写的。许多开发者最初觉得这种语法有点令人困惑。幸运的是，在 Visual Basic 2010 中，有一种更熟悉的形式可用：

```
Dim SquareIt As Func(Of Integer, Integer) = Function(x As Integer)
    Return x ^ 2
End Function
Dim i As Integer = 42
Console.WriteLine(SquareIt(i))
```

在此示例中，Lambda 被编写得更像一个普通函数，跨越多行，并带有 return 语句。虽然此函数只有一行，但你可以在 Lambda 表达式中包含所需的任何处理，就像在普通函数中一样。

这些表达式与常规函数的区别在于，它们实际上继承自 Delegate。这意味着它们实际上是代码对象，因此你甚至可以从方法返回它们。此外，因为它们继承自 Delegate，所以它们是可互换的。例如，如果你有两个使用相同签名的 Lambda，你可以声明一个方法来返回任何使用该签名的 Lambda：

```
Dim Square As Func(Of Integer, Integer) = Function(x As Integer) x ^ 2
Dim Cube As Func(Of Integer, Integer) = Function(x As Integer) x ^ 3
Function GetMath(ByVal v As Integer) As Func(Of Integer, Integer)
    'square even numbers
    If (v Mod 2) = 0 Then
        Return Square
    Else
        Return Cube
    End If
End Function
```

你的代码将针对参数运行相应的方法：

```
Dim nums = (1, 2, 3, 4, 5, 6, 7, 8, 9, 10)
For Each x In nums
    Dim f As Func(Of Integer, Integer)
    f = GetMath(x)
    Console.WriteLine("{0}: {1}", x, f(x))
Next
```

Lambda 表达式如何与 XML 配合使用？你一直在使用的 LINQ 表达式在内部是作为 Lambda 表达式编写的（LINQ 实际上就是 .NET 添加 Lambda 表达式的原因）。

此外，你可以使用自己的 Lambda 来简化复杂查询，通过用 Lambda 表达式替换查询。例如，以下代码打印你一直在使用的 hamlet.xml 文件中部分行的子集：

```
Dim doc As XElement = XElement.Load("...\..\hamlet.xml")
Dim speakers = {"OPHELIA", "LORD POLONIUS" }

Dim lines As List(Of String) =
    (From line In doc.Descendants("SPEECH") _
    (From item In As XElement _
    .Where(Function(item As XElement _
    Return (speakers.Contains(item.Descendants("SPEAKER").Value))
    End Function) _
    .Select(Function(elem As XElement _
    item.Descendants("SPEAKER").Value, _
    ControlChars.Quote, _
    item.Descendants("LINE").Value, _
    ControlChars.Quote) _
    End Function).ToList()

lines.ForEach(Sub(line)
    Console.WriteLine(line)
End Sub
```

代码片段来自 Lambdas

XML 文件被加载到 XElement 中进行处理，并初始化一个演讲者数组。

这使用了初始化数组的新语法。你想要返回数组中列出的任何人所说的话。你可以使用常规 LINQ 语法来做到这一点，但使用 Lambda 将 where 子句减少到几行。请注意，在此情况下，你仍然需要使用语句完成字符来分隔长查询。

在之前的示例中，Lambda 表达式首先编写，然后使用。但是，在此示例中，表达式实际上是在将要执行的位置编写的。你应该使用哪种形式取决于你试图完成什么以及应用程序的需求，就像你试图决定函数应作为独立函数还是内联编写一样。例如，如果你只需要访问一次或两次 Lambda，那么先编写它可能是个好主意。在此情况下，Lambda 仅使用一次，因此将其内联是更好的选择。此外，通过在 LINQ 查询中包含 Lambda，你可以更清楚地了解 Lambda 正在做什么（即在 where 子句中，Lambda 返回所需的记录，而在 Select 子句中，它格式化输出）。

第二个 Lambda 表达式用于 Select 子句，以串联 XML 中 <SPEECH> 元素的一些子节点。最后，整个结果集被转换为 List(Of String)。列表中的每个元素都是一个包含演讲者和台词的字符串：

> LORD POLONIUS 说：“按大众之说，这确实像一头骆驼。”

接下来，代码打印选定的台词（参见图 9-13）。在此情况下，它使用 Lambda 的新 Sub 版本。这与你之前使用的 Lambda 完全一样，只是它不返回任何值。

![](img/855329d412afe94041d9d66af91073f1_430_0.png)

图 9-13

虽然大多数开发者不需要创建 Lambda 表达式，但在处理 XML 或其他代码时，它们提供了强大的工具。

## 摘要

XML 的美妙之处在于它将数据表示与数据显示隔离开来。HTML 等技术包含与其显示格式紧密绑定的数据。XML 不存在此限制，同时又具有 HTML 的可读性。因此，Visual Basic 应用程序可用的 XML 设施非常广泛，.NET Framework 公开了大量与 XML 相关的功能、类和接口。

本章向你展示了如何使用 System.Xml.Serialization.XmlSerializer 序列化类。源代码样式属性是在序列化的配合下引入的。这种属性样式使将 XML 序列化自定义扩展到与类关联的源代码成为可能。关于序列化类方向需要记住的重要一点是，XML 格式的必要更改会变成基础源代码的更改。开发者应抵制重写序列化类以符合某个新 XML 数据标准（例如电影租赁机构联盟认可的示例电影订单格式）的诱惑。应首先考察通过 System.Xml.Query 命名空间公开的 XSLT 等技术作为替代方案。本章演示了如何使用 System.Xml.Query 命名空间中找到的类，利用 XSLT 样式表转换 XML 数据。

回顾了 System.Xml 命名空间中最有用的类和接口，包括支持文档样式 XML 访问的类：XmlDocument、XmlNode、XmlElement 和 XmlAttribute。System.Xml 命名空间还包含支持流式 XML 访问的类和接口：XmlReader 和 XmlWriter。

接下来，你了解了如何将 XML 与 ASP.NET 一起使用。虽然你可以将 XmlReader 和 XmlDocument（及相关）类与 ASP.NET 一起使用，但还包括一些控件来使处理 XML 更加容易。

本章还描述了如何使用 LINQ to XML 以及在读取和写入 XML 文件和 XML 源时可用的选项，无论源是静态还是动态。

你还了解了新的 LINQ to XML 辅助对象 XDocument、XElement、XNamespace、XAttribute 和 XComment。这些出色的新对象使处理 XML 比以往任何时候都更容易。

最后，你了解了 Lambda 表达式。虽然 Lambda 表达式并非专门用于 XML，但你了解了它们如何融入处理 XML 的解决方案中。

