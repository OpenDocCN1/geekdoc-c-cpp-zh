

使用晚期绑定会带来显著的性能损失。每个方法的存在都在运行时动态发现，而这一发现过程需要时间。此外，通过晚期绑定调用方法的机制，其效率远不及调用编译时已知方法的机制。

为了更明显地体现这一点，请修改 Form1 中的代码，添加一个显示距离的通用例程：

```vb
Private Sub btnEncapsulation_Click(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles btnEncapsulation.Click

    Dim obj As New Encapsulation
    ShowDistance(obj)

End Sub

Private Sub ShowDistance(ByVal obj As Object)
    MsgBox(obj.DistanceTo(10, 10))
End Sub
```

请注意，新的 ShowDistance 例程接受使用泛型 Object 数据类型的参数——因此你可以向其传递任何值——String、Integer 或你自己的自定义对象。但是，除非你传入例程的对象具有与所需方法签名匹配的 DistanceTo 方法，否则它将在运行时抛出异常。

你知道你的 Encapsulation 对象具有与该签名匹配的方法，因此你的代码运行正常。现在让我们添加另一个简单的类来演示多态性。通过选择 Project ▸ Add Class 向项目添加新类，并将其命名为 Poly.vb：

```vb
Public Class Poly
    Public Function DistanceTo(ByVal x As Single, ByVal y As Single) As Single
        Return x * y
    End Function
End Class
```

这个类已经简单到不能再简单了。它将 DistanceTo 方法作为其接口的一部分公开，并为该接口提供了非常基本的实现。

你可以使用多态性，用这个新类替换 Encapsulation 类，而无需更改 ShowDistance 方法。返回到 Form1 中的代码并进行以下更改：

```vb
Private Sub btnEncapsulation_Click(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles btnEncapsulation.Click

    Dim obj As New Poly
    ShowDistance(obj)

End Sub
```

尽管你将传递给 ShowDistance 的对象的类更改为具有不同整体接口和不同实现的类，但 ShowDistance 中调用的方法保持一致，因此你的代码将运行。

## 使用多个接口的多态性

晚期绑定灵活且易于使用，但并非理想，因为它会破坏 IDE 和编译器的类型检查，而类型检查能帮助你在开发过程中修复因拼写错误导致的 bug。它还会对性能产生负面影响。

实现多态性的另一种方法是使用多个接口。这种方法避免了晚期绑定，这意味着 IDE 和编译器可以在你输入和编译代码时检查你的代码。此外，由于编译器可以访问你调用的每个方法的所有信息，你的代码运行速度快得多。

从 OOExample 项目中 Form1 的代码中删除 Option Strict 指令。这会导致代码中突出显示一些语法错误，但不用担心——你很快就会修复它们。

Visual Basic 不仅通过晚期绑定支持多态性，还通过其对多个接口的支持实现了一种更严格的多态性形式。（之前你学习过多个接口，包括使用 Implements 关键字以及如何定义接口。）

使用晚期绑定时，你学会了如何通过让所有对象都使用 Object 数据类型来将它们视为平等。使用多个接口时，你可以通过让所有对象都实现一个共同的数据类型或接口来将它们视为平等。

这种方法的好处是它是强类型的，这意味着 IDE 和编译器可以帮助你找到因拼写错误导致的错误，因为所有方法和参数的名称和数据类型在设计时都是已知的。它在性能方面也很快：由于编译器了解这些方法，它可以使用优化的机制来调用它们，尤其是与晚期绑定中使用的动态机制相比。

返回项目以使用多个接口实现多态性。首先，使用 Project ▸ Add Module 菜单选项向项目添加一个模块，并将其命名为 Interfaces.vb。将模块代码块替换为接口声明：

```vb
Public Interface IShared
    Function CalculateDistance(ByVal x As Single, ByVal y As Single) As Single
End Interface
```

来自 Interfaces 的代码片段

现在你可以让 Encapsulation 和 Poly 类都实现此接口。首先，在 Encapsulation 类中添加以下代码：

```vb
Public Class Encapsulation
    Implements IShared

    Private mX As Single
    Private mY As Single

    Public Function CalculateDistanceTo(ByVal x As Single, ByVal y As Single) _
        As Single Implements IShared.CalculateDistance

        Return Config.Sqrt((X - x) ^ 2 + (Y - y) ^ 2)
    End Function
End Class
```

来自 Encapsulation 的代码片段

在这里，你正在实现 IShared 接口，并且由于 CalculateDistance 方法的签名与你现有的 DistanceTo 方法的签名匹配，你只是指示它应作为 CalculateDistance 的实现。

你可以在 Poly 类中做类似的更改：

```vb
Public Class Poly
    Implements IShared

    Public Function DistanceTo(ByVal x As Single, ByVal y As Single) As Single _
        Implements IShared.CalculateDistance

        Return x + y
    End Function
End Class
```

来自 Poly 的代码片段

现在这个类也实现了 IShared 接口，你已准备好在代码中看到多态性的实现。打开 Form1 的代码窗口并按以下方式更改 ShowDistance 方法：

```vb
Private Sub ShowDistance(ByVal obj As IShared)
    MsgBox(obj.CalculateDistance(10, 10))
End Sub
```

请注意，这消除了你在从 Form1 中删除 Option Strict 指令后看到的编译器错误。你不再使用泛型 Object 数据类型接受参数，而是现在接受一个 IShared 参数——一种 IDE 和编译器都已知的强类型数据。在代码本身中，你正在调用该接口定义的 CalculateDistance 方法。

此例程现在可以接受任何实现 IShared 的对象，无论该对象是从哪个类创建的，也无论该对象可能实现了哪些其他接口。这里你关心的只是该对象是否实现了 IShared。

## 通过反射实现多态性

你已经学习了如何使用晚期绑定在任何任意对象上调用方法，只要该对象具有与你试图调用的方法签名匹配的方法。你还了解了多个接口的使用，这使你能够通过更快的早期绑定技术实现多态性。这些技术的挑战在于，晚期绑定可能速度慢且难以调试，而多个接口可能有些僵化和不灵活。

反射登场了。反射是内置于 .NET Framework 的一种技术，它使你能够编写代码来查询程序集，以动态确定其包含的类和数据类型。使用反射，你可以将程序集加载到你的进程中，创建这些类的实例，并调用它们的方法。

当你使用晚期绑定时，Visual Basic 会在幕后代表你使用 System.Reflection 命名空间。System.Reflection 命名空间可以通过让你遍历有关程序集或类的信息，让你深入了解类。你也可以选择手动使用反射。这使你在与对象交互的方式上拥有更大的灵活性。

例如，假设你想调用的类位于磁盘上的某个其他程序集中——一个你在编译项目时没有从项目中明确引用的程序集。你如何动态地查找、加载和调用这样的程序集？反射使你能够做到这一点，前提是该程序集是多态的。换句话说，它要么有一个你期望的接口，要么有一组你可以通过晚期绑定调用的方法。

为了了解反射如何与晚期绑定配合使用，我们将在单独的程序集（项目）中创建一个新类，并从现有应用程序中使用它。选择 File ▸ Add Project ▸ New Project 向解决方案添加一个新的类库项目。将其命名为“Objects”。它以一个单一的类模块开始，你可以将其用作起点。将该类中的代码更改为以下内容：

```vb
Public Class External
    Public Function DistanceTo(ByVal x As Single, ByVal y As Single) As Single
        Return x * y
    End Function
End Class
```

来自 External 的代码片段

现在通过选择 Build ▸ Build Objects 编译程序集。接下来，打开 Form1 的代码窗口。在顶部添加一个 Imports 语句，并重新添加 Option Strict Off 语句：

```vb
Option Strict Off
Imports System.Reflection
```

请记住，因为你正在使用晚期绑定，Form1 也必须使用 Option Strict Off。否则，晚期绑定不可用。

