

例如，添加以下代码：

```
Public Interface IPrintableObject
    Function Label(ByVal Index As Integer) As String
    Function Value(ByVal Index As Integer) As String
    ReadOnly Property Count() As Integer
End Interface
```

*来自 Interfaces 的代码片段*

这定义了一个新的数据类型，有点像创建类或结构，您可以在声明变量时使用它。例如，您现在可以声明类型为 `IPrintableObject` 的变量：

```
Private printable As IPrintableObject
```

您还可以让自己的类实现此接口，这要求每个类都为接口中定义的三个方法提供实现代码。

在类中实现接口之前，让我们看看如何使用接口编写一个通用例程，该例程可以打印任何实现 `IPrintableObject` 的对象。

## 使用接口

接口定义了对象如果选择支持该接口所需实现的方法和事件（包括参数和数据类型）。这意味着，仅凭接口定义，您就可以轻松编写可与任何实现该接口的对象交互的代码，即使您不知道这些对象的本机数据类型是什么。

要了解如何编写此类代码，让我们在窗体中创建一个简单的例程，该例程可以从任何实现 `IPrintableObject` 的对象向 IDE 的输出窗口显示数据。打开窗体的代码窗口并添加以下例程：

```
Public Sub PrintObject(ByVal obj As IPrintableObject)
    Dim index As Integer

    For index = 0 To obj.Count
        Debug.Write(obj.Label(index) & " - ")
        Debug.WriteLine(obj.Value(index))
    Next
End Sub
```

*来自 Form1 的代码片段*

请注意，您正在接受类型为 `IPrintableObject` 的参数。这就是使用次要接口的方式，即将一种类型的对象当作实际上是接口类型来对待。只要传递给此例程的对象实现了 `IPrintableObject` 接口，您的代码就能正常工作。

在 `PrintObject` 例程中，您假设该对象将实现 `IPrintableObject` 接口的三个元素——`Count`、`Label` 和 `Value`。次要接口可以包含方法、属性和事件，很像默认接口，但接口本身是使用一些特殊语法定义和实现的。

既然您有了通用打印例程，就需要一种方法来调用它。打开 Form1 的设计器，添加一个按钮，并将其命名为 `btnPrint`。双击按钮并将以下代码放在其后面：

```
Private Sub btnPrint_Click(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles btnPrint.Click

    Dim obj As New Employee("Andy")

    obj.EmployeeNumber = 123
    obj.BirthDate = #1/1/1980#
    obj.HireDate = #1/1/1996#

    PrintObject(obj)
End Sub
```

*来自 Form1 的代码片段*

这段代码只是初始化一个 Employee 对象并调用 PrintObject 例程。当然，这段代码会产生运行时异常，因为 PrintObject 期望一个实现 IPrintableObject 的参数，而 Employee 并未实现此类接口。让我们继续，在 Employee 中实现该接口，以便您了解其工作原理。

## 实现接口

任何类（抽象基类除外）都可以通过使用 Implements 关键字来实现接口。例如，您可以通过添加以下行在 Employee 中实现 IPrintableObject 接口：

```
Public Class Employee
    Inherits Person
    Implements IPrintableObject
```

这会导致任何作为 Employee 实例创建的对象都公开该接口。添加此行代码并按 Enter 键会触发 IDE 为您的类添加接口的框架方法。您只需为这些方法提供实现（编写代码）即可。

> 要实现接口，必须实现该接口定义的所有方法和属性。

但是，在实际实现接口之前，让我们创建一个数组来包含数据字段的标签，以便您可以通过 IPrintableObject 接口返回它们。将以下代码添加到 Employee 类中：

```
Public Class Employee
    Inherits Person
    Implements IPrintableObject

    Private mLabels() As String = {"ID", "Age", "HireDate"}
    Private mHireDate As Date
    Private mSalary As Double
```

*来自 Employee 的代码片段*

要实现接口，您需要创建与接口中定义的参数和返回数据类型相同的方法和属性。每个方法或属性的实际名称无关紧要，因为您正在使用 Implements 关键字将内部方法名称链接到接口定义的外部方法名称。只要方法签名匹配，一切就绪。

这也适用于作用域。尽管接口及其方法和属性是公开可用的，但您不必将实际方法和属性声明为公共。在许多情况下，您可以将其实现为私有，因此它们不会成为本机接口的一部分，而仅通过次要接口公开。

但是，如果您确实有一个带有方法签名的公共方法，可以使用它来实现接口中的方法。这有一个有趣的副作用，即该方法既为对象本机接口上的方法提供实现，也为次要接口上的方法提供实现。

在此示例中，您将使用私有方法，因此它仅为 IPrintableObject 接口提供实现。通过将以下代码添加到 Employee 来实现 Label 方法：

```
Private Function Label(ByVal index As Integer) As String _
    Implements IPrintableObject.Label

    Return mLabels(index)

End Function
```

这只是一个常规私有方法，它从预初始化数组中返回一个 String 值。有趣的部分是方法声明上的 Implements 子句：

```
Private Function Label(ByVal index As Integer) As String _
    Implements IPrintableObject.Label
```

以这种方式使用 Implements 关键字，表示此特定方法是 IPrintableObject 接口上 Label 方法的实现。私有方法的实际名称可以是任何名称。正是 Implements 子句的使用使其起作用。唯一的要求是参数数据类型和返回值数据类型必须与 IPrintableObject 接口方法中定义的相匹配。

这与使用 Handles 子句来指示哪个方法应处理事件非常相似。事实上，与 Handles 子句一样，Implements 子句允许您有一个逗号分隔的列表，列出应由此单个函数实现的接口方法。

然后，您可以继续通过将此代码添加到 Employee 来实现 IPrintableObject 接口定义的其他两个元素：

```
Private Function Value(ByVal index As Integer) As String _
    Implements IPrintableObject.Value

    Select Case index
        Case 0
            Return CStr(EmployeeNumber)
        Case 1
            Return CStr(Age)
        Case Else
            Return Format(HireDate, "Short date")
    End Select
End Function

Private ReadOnly Property Count() As Integer _
    Implements IPrintableObject.Count
    Get
        Return UBound(mLabels)
    End Get
End Property
```

现在您可以运行此应用程序并单击按钮。IDE 中的输出窗口将显示您的结果，按相应情况显示 ID、年龄和雇佣日期值。

任何对象都可以在 IPrintableObject 接口背后创建类似的实现，而窗体中的 PrintObject 例程将继续工作，无论对象本身的本机数据类型如何。

## 重用常见实现

次要接口保证所有实现给定接口的对象都具有完全相同的方法和事件，包括相同的参数。

