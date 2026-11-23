

为了让 OfficeEmployee 中的属性成为重写方法，而不是隐藏方法，以演示此工作原理：

```
Public Overloads Overrides Property Name() As String
    Get
        Return MyBase.Name(NameTypes.Informal)
    End Get
    Set(ByVal value As String)
        MyBase.Name = value
    End Set
End Property
```

OfficeEmployee 中的代码片段

做出此更改，并根据您之前的测试，您知道 Person 中的 ToString 实现会自动调用此重写版本的 Name 属性，因为对 Name 方法的调用遵循虚方法的常规规则。事实上，如果您现在运行应用程序，窗体上的 Name 字段将显示 Freddy，即该人员的非正式名称。

您可以通过使用 MyClass 关键字强制使用当前类中的实现。按如下方式更改 Person 中的 ToString 方法：

```
Public Overrides Function ToString() As String
    Return MyClass.Name
End Function
```

您现在正在调用 Name 方法，但您是使用 MyClass 关键字来完成的。当您运行应用程序并单击按钮时，窗体中的 Name 字段将显示 Freddy 而非 Freddy，这证明 Person 中的实现已被调用，尽管对象本身的数据类型是 OfficeEmployee。

ToString 方法从 Person 调用，因为 Employee 和 OfficeEmployee 均未提供重写实现。然后，由于您使用了 MyClass 关键字，Name 方法直接从 Person 调用，明确违背了您通常期望的默认行为。

## 构造函数

如第 2 章中所述，您可以在类中提供一个名为 New 的特殊构造函数方法，它将是实例化对象时首先运行的代码。您还可以通过构造函数方法接收参数，从而使创建对象的代码能够在创建过程中将数据传递给对象。

构造函数方法受继承的影响与常规方法不同。一个普通的 Public 方法，例如 Person 类上的 BirthDate，会自动被任何子类继承。从那里，您可以像前面讨论的那样对该方法进行重载、重写或隐藏。

### 简单构造函数

构造函数并不完全遵循相同的规则。为了探索差异，让我们在 Person 类中实现一个简单的构造函数方法：

```
Public Sub New()
    Debug.WriteLine("Person constructor")
End Sub
```

如果您现在运行应用程序，将在 IDE 的输出窗口中看到显示的文本。即使窗体中的代码正在创建 OfficeEmployee 类型的对象，也会发生这种情况：

```
Dim person As Employee = New OfficeEmployee()
```

正如您所料，基类 Person 中的 New 方法作为 OfficeEmployee 对象构造过程的一部分被调用——简单的继承在起作用。但是，如果您在 OfficeEmployee 类本身中实现一个 New 方法，就会出现有趣的情况：

```
Public Sub New()
    Debug.WriteLine("OfficeEmployee constructor")
End Sub
```

请注意，您并未使用 Overrides 关键字，也未将 Person 类中的方法标记为 Overridable。这些关键字在此上下文中没有用处，事实上，如果您尝试在构造函数方法上使用它们，将会导致语法错误。

当您现在运行应用程序时，您可能会预期只有 OfficeEmployee 中的 New 实现会被调用。当然，这正是普通重写方法会发生的情况。当然，New 并未被重写，因此当您运行应用程序时，两个实现都会运行，并且两个字符串都会输出到 IDE 的输出窗口中。

请注意，Person 类中的实现首先运行，随后是 OfficeEmployee 类中的实现。这是因为在创建对象时，继承链中所有类的构造函数都会被调用，从基类开始，逐个包含所有子类。事实上，如果您在 Employee 类中实现一个 New 方法，您可以看到它也会被调用：

```
Public Sub New()
    Debug.WriteLine("Employee constructor")
End Sub
```

运行应用程序并单击按钮后，输出窗口中会出现三个字符串。所有三个构造函数方法都已被调用，从 Person 类到 OfficeEmployee 类。

### 构造函数深入探讨

无参数构造函数的规则相当简单直接，但如果您开始要求构造函数带有参数，事情就会变得稍微复杂一些。

要理解原因，您需要考虑即使是简单构造函数是如何被调用的。虽然您可能将其视为从基类向下通过所有子类一直到最终子类的调用，但实际发生的情况略有不同。

特别是，首先被调用的是子类的 New 方法。但是，Visual Basic 会在编译时自动向您的例程中插入一行代码。例如，在您的 OfficeEmployee 类中，您有一个构造函数：

```
Public Sub New()
    Debug.WriteLine("OfficeEmployee constructor")
End Sub
```

在幕后，Visual Basic 插入了实际上是对您父类构造函数的调用。您可以通过使用 MyBase 关键字手动执行此操作，只需做出以下更改：

```
Public Sub New()
    MyBase.New()
    Debug.WriteLine("OfficeEmployee constructor")
End Sub
```

此调用必须是构造函数中的第一行。如果您在此行之前放置任何其他代码，将收到语法错误，指示您的代码无效。由于此调用始终是必需的，并且始终必须是任何构造函数中的第一行，因此 Visual Basic 会自动为您插入它。

请注意，如果您没有通过实现 New 方法在类中显式提供构造函数，Visual Basic 会在幕后为您创建一个。自动创建的方法只有一行代码：

```
MyBase.New()
```

所有类都有构造函数方法，要么是您在编写 New 方法时显式创建的，要么是 Visual Basic 在编译类时隐式创建的。

> 构造函数方法有时被称为 ctor，即 constructor 的缩写。此术语常被 ILDASM 或 .NET Reflector 等工具使用。

通过始终将 MyBase.New 作为每个构造函数中的第一行来调用，您可以保证实际上首先运行的是顶层基类中 New 的实现。每个子类都会调用父类实现，一直沿继承链向上，直到只剩下基类。然后运行其代码，随后是每个单独的子类，如前面所示。

### 带参数的构造函数

当构造函数不需要参数时，这工作得很好，但如果构造函数确实需要参数，Visual Basic 就无法自动代表您进行该调用。毕竟，Visual Basic 如何知道您想作为参数传递哪些值呢？

要了解此工作原理，请将 Person 类中的 New 方法更改为需要一个 Name 参数。您可以使用该参数来初始化对象的 Name 属性：

```
Public Sub New(ByVal name As String)
    Me.Name = name
    Debug.WriteLine("Person constructor")
End Sub
```

现在您的构造函数需要一个 String 参数，并使用它来初始化 Name 属性。您正在使用 Me 关键字来使代码更易读。有趣的是，编译器实际上理解并正确编译以下代码：

Name = name

然而，对于阅读代码的开发人员来说，这完全不清楚。通过在属性名称前加上 Me 关键字，您明确表明正在调用对象上的属性并为其提供参数值。

此时，您的应用程序无法编译，因为 Employee 类的 New 方法中存在错误。具体来说，Visual Basic 自动调用 Person 类构造函数的尝试失败了，因为它不知道应该为这个新的 name 参数传递什么数据值。您有三种方法可以解决此错误：

- 将 name 参数设为 Optional。
- 用另一个不需要参数的实现重载 New 方法。
- 从 Employee 类内部手动提供 Name 参数值。

如果将 Name 参数设为 Optional，则表示 New 方法可以带参数或不带参数进行调用。因此，一个可行的选项是不带参数调用该方法，这样 Visual Basic 默认不带参数调用它的方式就可以正常工作。

如果您重载 New 方法，则可以实现一个不接受任何参数的第二个 New 方法，再次允许 Visual Basic 的默认行为如您所见地工作。请记住，此解决方案仅调用不带参数的重载版本的 New；需要参数的版本不会被调用。

修复错误的最后一种方法是简单地从 Employee 类的 New 方法内部自行提供参数值。为此，请按如下所示更改 Employee 类：

```
Public Sub New()
    MyBase.New("George")
    Debug.WriteLine("Employee constructor")
End Sub
```

