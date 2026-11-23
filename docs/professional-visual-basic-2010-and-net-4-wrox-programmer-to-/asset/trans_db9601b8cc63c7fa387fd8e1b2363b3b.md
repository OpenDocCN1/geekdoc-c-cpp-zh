

## 重载共享方法

共享方法可以使用 Overloads 关键字进行重载，方式与重载实例方法相同。这意味着只要参数列表与原始实现不同，子类就可以为共享方法添加新的实现。

例如，你可以向 Employee 添加 Compare 方法的新实现：

```
Public Overloads Shared Function Compare(ByVal employee1 As Employee, _
    ByVal employee2 As Employee) As Boolean
    Return (employee1.EmployeeNumber = employee2.EmployeeNumber)
End Function
```

此新实现比较的是两个 Employee 对象，而不是两个 Person 对象，实际上是按员工编号而非姓名进行比较。你可以增强窗体中 btnCompare 背后的代码以设置 EmployeeNumber 属性：

```
Private Sub btnCompare_Click(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles btnCompare.Click
    Dim emp1 As New Employee("Fred")
    Dim emp2 As New Employee("Mary")
    emp1.EmployeeNumber = 1
    emp2.EmployeeNumber = 1
    MsgBox(Employee.Compare(emp1, emp2))
End Sub
```

虽然这两个对象具有相同的 EmployeeNumber 值可能没什么意义，但这确实证明了一个观点。现在运行应用程序时，即使对象的 Name 值不同，你的 Compare 过程也会返回 True，证明你正在调用期望两个 Employee 对象作为参数的方法的重载版本。

重载的实现可在 Employee 类或任何从 Employee 派生的类（例如 OfficeEmployee）上使用。如果直接从 Person 调用，则不可用，因为该类仅包含原始实现。

## 隐藏共享方法

共享方法也可以被子类隐藏。这允许你做一些非常有趣的事情，包括将共享方法转换为实例方法或反之。你甚至可以保持方法为共享，但改变其工作方式和声明方式。简而言之，与实例方法一样，你可以使用 Shadows 关键字在子类中完全替换和更改共享方法。

要了解此功能的工作原理，请使用 Shadows 关键字更改 OfficeEmployee 中 Compare 方法的性质：

```
Public Shared Shadows Function Compare(ByVal person1 As Person, _
    ByVal person2 As Person) As Boolean
    Return (person1.Age = person2.Age)
End Function
```

请注意，此方法与你在 `Person` 类中实现的原始 `Compare` 方法具有相同的签名；但这里不是按姓名比较，而是按年龄比较。对于普通方法，你可以通过重写来实现这一点，但 `Shared` 方法不能被重写，因此你唯一能做的就是隐藏它。

当然，隐藏的实现仅可通过 `OfficeEmployee` 类使用。继承链中更高层的 `Person` 和 `Employee` 类都不知道此隐藏版本的方法存在。

要在 `Form1` 代码中使用此功能，可以按如下方式更改 `btnCompare` 的代码：

```
Private Sub btnCompare_Click(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles btnCompare.Click

    Dim emp1 As New Employee("Fred")
    Dim emp2 As New Employee("Mary")

    emp1.Age = 20
    emp2.Age = 25

    MsgBox(OfficeEmployee.Compare(emp1, emp2))
End Sub
```

现在你不是在设置 `EmployeeNumber` 值，而是在对象上设置 `Age` 值。更重要的是，请注意你现在是通过 `OfficeEmployee` 类而不是通过 `Employee` 或 `Person` 来调用 `Compare` 方法。这会导致调用方法的新版本，并比较对象的年龄，返回 `False`。

## 共享事件

如第 2 章所述，你可以创建共享事件，即可以由类中的共享方法或实例方法引发的事件，而常规事件只能从实例方法内部引发。

当你从定义共享事件的类继承时，新子类会自动获得该事件，与常规事件一样。与实例事件一样，共享事件不能由子类内的代码引发；只能使用在声明事件的类中的代码中使用的 `RaiseEvent` 关键字来引发。如果你希望能够从子类的方法中引发该事件，则需要在基类上实现一个 Protected 方法，该方法实际调用 `RaiseEvent`。

这与本章前面看到的内容无不同，只是对于共享事件，你可以使用标记为共享的 Protected 作用域方法来引发事件，而不是使用实例方法。

## 创建抽象基类

到目前为止，你已经了解了如何从类继承、如何重载和重写方法，以及虚方法的工作原理。在迄今为止的所有示例中，父类本身都很有用，可以实例化并执行一些有意义的工作。但是，有时你希望创建一个只能用作继承基类的类。

## MustInherit 关键字

当前的 `Person` 类正在用作基类，但也可以直接实例化以创建类型为 `Person` 的对象。同样，`Employee` 类也正在用作你创建的从它派生的 `OfficeEmployee` 类的基类。

如果你希望类仅用作基类，可以使用 `MustInherit` 关键字，从而防止任何人直接基于该类创建对象，而是要求他们先创建子类，然后基于该子类创建对象。

在创建现实世界概念和实体的对象模型时，这非常有用。你将在本章后面了解如何利用此功能。将 Person 更改为使用 MustInherit 关键字：

```
Public MustInherit Class Person
```

这对 Person 内部的代码或任何从它继承的类都没有影响，但这意味着没有代码可以直接从 Person 类实例化对象；相反，你只能基于 Employee 或 OfficeEmployee 创建对象。

这不会阻止你声明 Person 类型的变量；它只是阻止你使用 New Person 创建对象。你也可以毫无困难地继续使用 Person 类中的 Shared 方法。

## MustOverride 关键字

另一个选择是创建一个必须由子类重写的方法（Sub、Function 或 Property）。当你创建一个提供某些行为但依赖子类也提供其他行为才能正常工作的基类时，可能需要这样做。这是通过在方法声明上使用 MustOverride 关键字来实现的。

如果类包含任何标记为 MustOverride 的方法，则类本身也必须使用 MustInherit 关键字声明，否则会出现语法错误。

## Public MustInherit Class Person

这很合理。如果你要求在子类中重写方法，那么理所当然你的类不能直接实例化；它必须被子类化才能有用。

让我们看看这是如何工作的，在 Person 中添加一个没有实现且必须由子类重写的 LifeExpectancy 方法：

```
Public MustOverride Function LifeExpectancy() As Integer
```

请注意，该方法没有 End Function 或任何其他关联代码。使用 MustOverride 时，你不能在类中为该方法提供任何实现。这种方法称为抽象方法或纯虚函数，因为它只定义接口，没有实现。

以这种方式声明的方法必须在任何继承自你基类的子类中重写。如果你不重写这些方法之一，将在子类中生成语法错误且无法编译。你需要修改 Employee 类以为此方法提供实现：

```
Public Overrides Function LifeExpectancy() As Integer
    Return 90
End Function
```

此时你的应用程序将编译并运行，因为你现在正在 Employee 中重写 LifeExpectancy 方法，因此满足所需条件。

## 抽象基类

你可以结合这两个概念，同时使用 MustInherit 和 MustOverride，来创建所谓的抽象基类，有时也称为虚类。这是一个不提供实现、仅提供可用于创建子类的接口定义的类，如以下示例所示：

```
Public MustInherit Class AbstractBaseClass
    Public MustOverride Sub DoSomething()
    Public MustOverride Sub DoOtherStuff()
End Class
```

在创建框架或系统的高级概念元素时，此技术非常有用。任何继承 AbstractBaseClass 的类都必须实现 DoSomething 和 DoOtherStuff；否则，将出现语法错误。

