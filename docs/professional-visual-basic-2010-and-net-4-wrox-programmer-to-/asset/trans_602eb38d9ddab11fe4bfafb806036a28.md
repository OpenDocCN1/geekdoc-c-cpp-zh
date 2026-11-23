

Implements 子句将您的实际实现链接到接口上的特定方法。例如，您的 Value 方法使用以下子句链接到 IPrintableObject.Value：

```
Private Function Value(ByVal Index As Integer) As String _
Implements IPrintableObject.Value
```

有时，您的方法可能可以充当多个方法的实现，无论是同一接口还是不同接口上的方法。

将以下接口定义添加到 Interfaces.vb：

```
Public Interface IValues
Function GetValue(ByVal index As Integer) As String
End Interface
```

此接口仅定义一个方法 GetValue。请注意，它定义了一个 Integer 参数和 String 返回类型，与 IPrintableObject 中的 Value 方法相同。尽管方法名和参数变量名不匹配，但重要的是参数和返回值的数据类型匹配。

现在打开 Employee 的代码窗口。您将让它在 IPrintableObject 接口之外实现这个新接口：

```
Public Class Employee
Implements Person
Implements IPrintableObject
Implements IValues
```

Employee 的代码片段

您已经有一个返回值的方法。与其重新实现该方法，不如将这个新的 GetValues 方法链接到您现有的方法。您可以轻松做到这一点，因为 Implements 子句允许您提供逗号分隔的方法名列表：

```
Private Function GetValues(ByVal Index As Integer) As String _
Implements IPrintableObject.Value, IValues.GetValue
```

```
Select Case Index
Case 0
Return CStr(EmployeeNumber)
Case 1
Return CStr(Age)
Case Else
Return Format(HireDate, "Short date")
End Select
End Function
```

Employee 的代码片段

这与第 2 章中介绍的 Handles 关键字的用法非常相似。类中的单个方法，无论作用域或名称如何，都可以用于实现其他接口定义的任意数量的方法，只要参数和返回值的数据类型都匹配即可。

## 组合接口和继承

您可以同时组合次要接口的实现和继承。当您从实现接口的类继承时，新子类会自动从基类获得接口和实现。如果您指定基类方法是可重写的，则子类可以重写这些方法。这不仅重写了本机接口的基类实现，还重写了接口的实现。例如，您可以按如下方式在接口中声明 Value 方法：

```
Public Overridable Function Value(ByVal Index As Integer) As String _
    Implements IPrintableObject.Value, IValues.GetValue
```

现在它是 Public 的，因此可在本机接口上使用，并且既是 IPrintableObject 接口的一部分，也是 IValues 接口的一部分。这意味着您可以在客户端代码中以三种方式访问该属性：

```
Dim emp As New Employee()
Dim printable As IPrintableObject = emp
Dim values As IValues = emp

Debug.WriteLine(emp.Value(0))
Debug.WriteLine(printable.Value(0))
Debug.WriteLine(values.GetValue(0))
```

请注意，您现在还在声明中使用了 Overrides 关键字。这意味着 Employee 的子类（例如 OfficeEmployee）可以重写 Value 方法。无论您是直接调用对象还是通过接口调用，都会调用重写后的方法。

在基类中将接口实现与可重写方法相结合，可以提供非常灵活的对象设计。

## 抽象

抽象是指在不考虑具有这些属性或行为的特定对象的情况下，思考特定属性或行为的过程。抽象仅仅是语言创建“黑盒”代码的能力，即获取一个概念并在程序中创建该概念的抽象表示。

例如，Customer 对象是现实世界客户的抽象表示。DataSet 对象是一组数据的抽象表示。

抽象使您能够识别事物的相似之处并忽略差异，以一般术语思考而不是具体细节。TextBox 控件是一种抽象，因为您可以将其放置在窗体上，然后通过设置属性将其定制为您的需求。Visual Basic 使您能够使用类定义抽象。

任何允许开发者创建可从中实例化对象的类的语言都符合此标准，Visual Basic 也不例外。您可以轻松创建一个表示客户的类，本质上提供了一个抽象。然后您可以创建该类的实例，每个对象都可以有自己的属性，代表特定客户。

在 Visual Basic 中，您通过使用 Class 关键字创建类来实现抽象。要查看此操作，请打开 Visual Studio 并创建一个名为“OOExample”的新 Visual Basic Windows Forms Application 项目。打开项目后，使用 Project ➤ Add Class 菜单选项向项目添加新类。将新类命名为 Customer.vb，并添加一些代码，使该类以抽象方式表示现实世界中的客户：

```
Public Class Customer
    Private mID As Guid = Guid.NewGuid
    Private mName As String
    Private mPhone As String

    Public Property ID() As Guid
        Get
            Return mID
        End Get
        Set(ByVal value As Guid)
            mID = value
        End Set
    End Property

    Public Property Name() As String
        Get
            Return mName
        End Get
        Set(ByVal value As String)
            mName = value
        End Set
    End Property

    Public Property Phone() As String
        Get
            Return mPhone
        End Get
        Set(ByVal value As String)
            mPhone = value
        End Set
    End Property
End Class
```

您知道真实客户比 ID、姓名和电话号码复杂得多；但与此同时，您也知道从抽象意义上讲，您的客户确实有姓名和电话号码，并且您会为他们分配唯一的 ID 号来跟踪他们。在此示例中，您使用全局唯一标识符 (GUID) 作为唯一 ID。因此，给定 ID、姓名和电话号码，您就知道正在处理哪个客户，因此您在应用程序中拥有一个完全有效的客户抽象。

然后，您可以通过使用数据绑定将对象链接到窗体，在代码中使用此客户的抽象表示。首先，通过选择 Build ➤ OOExample 生成项目。然后单击 Data ➤ Show Data Sources 菜单选项打开 Data Sources 窗口。在窗口中选择 Add New Data Source 链接以打开 Data Source Configuration Wizard。在向导中，选择添加新的 Object 数据源，单击 Next，然后选择您的 Customer 类，如图 3-11 所示。

![](img/855329d412afe94041d9d66af91073f1_228_0.png)

图 3-11

完成向导。如果您正在使用设计视图，Customer 类将显示为可用数据源，如图 3-12 所示。

单击窗口中的 Customer。Customer 应该将其显示更改为组合框。打开组合框并将选择从 DataGridView 更改为详细信息。这样，您就可以在窗体上获得对象的详细信息视图。打开 Form1 的设计器，并将 Customer 类从 Data Sources 窗口拖动到窗体上。结果应该类似于图 3-13 所示的对话框。

![](img/855329d412afe94041d9d66af91073f1_229_0.png)

图 3-12

![](img/855329d412afe94041d9d66af91073f1_229_1.png)

图 3-13

现在您只需要添加代码来创建 Customer 类的实例，以充当窗体的数据源。双击窗体以打开其代码窗口并添加以下代码：

```
Public Class Form1
    Private Sub Form_Load(ByVal sender As System.Object, _
        ByVal e As System.EventArgs) Handles MyBase.Load
        Me.CustomerBindingSource.DataSource = New Customer()
    End Sub
End Class
```

Form1 的代码片段

您正在使用 Windows Forms 将对象上的属性进行数据绑定的功能。您将在稍后了解更多数据绑定的知识。目前，只需知道窗体上的控件会自动绑定到对象上的属性即可。

现在，您有一个简单的用户界面 (UI)，既可以显示 Customer 对象中的数据，也可以更新数据，该对象为 UI 开发者提供了客户的抽象表示。运行应用程序时，您将看到类似图 3-14 所示的显示。

在这里，您显示了预生成的 ID 值，并直接在窗体中输入了 Name 和 Phone 的值。

![](img/855329d412afe94041d9d66af91073f1_229_2.png)

图 3-14

