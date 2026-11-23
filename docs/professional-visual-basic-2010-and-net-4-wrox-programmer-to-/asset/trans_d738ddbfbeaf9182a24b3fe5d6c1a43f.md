

有了这一更改，你需要提供两个参数值。现在按如下所示添加第二个实现：

```vb
Public Sub New()
   Phone("home") = "555-1234"
   Phone("work") = "555-5678"
End Sub
```

第二个实现不接受任何参数，这意味着你现在可以用两种不同的方式创建 Person 对象——要么不带参数，要么传递姓名和出生日期：

```vb
Dim myPerson As New Person()
```

或

```vb
Dim myPerson As New Person("Fred", "1/11/60")
```

这种功能非常强大，因为它使你能够定义应用程序创建对象的各种方式。事实上，Visual Studio IDE 会考虑到这一点，因此当你输入创建对象的代码时，Intellisense 提示会显示该方法的重载变体，为类提供一定程度的自动文档。

## 共享方法、变量和事件

迄今为止，你构建或使用的所有方法都是实例方法，即在调用之前需要有类的实际实例的方法。这些方法使用实例变量或成员变量来完成工作，这意味着它们一直在处理每个对象独有的一组数据。

使用 Visual Basic，你可以创建属于类而非特定对象的变量和方法。换句话说，这些变量和方法属于给定类的所有对象，并在类的所有实例之间共享。

你可以使用 Shared 关键字来指示哪些变量和方法属于类，而不是特定对象。例如，你可能想知道应用程序运行期间创建的 Person 对象总数——一种统计计数器。

### 共享变量

由于常规变量对每个 Person 对象都是唯一的，因此它们无法让你轻松跟踪创建的 Person 对象总数。但是，如果你有一个在 Person 类的所有实例中都具有共同值的变量，你可以将其用作计数器。将以下变量声明添加到 Person 类：

```vb
Public Class Person
   Implements IDisposable
   Private Shared mCounter As Integer
```

通过使用 Shared 关键字，你指示该变量的值应在应用程序中的所有 Person 对象之间共享。这意味着如果一个 Person 对象将值设为 42，那么所有其他 Person 对象都会将该值视为 42：它是一段共享数据。

你现在可以在代码中使用此变量。例如，你可以向构造方法 New 添加代码来递增该变量，使其充当计数器——每创建一个新 Person 对象就加 1。按如下所示更改 New 方法：

```vb
Public Sub New()
   Phone("home") = "555-1234"
   Phone("work") = "555-5678"
   mCounter += 1
End Sub
```

```vb
Public Sub New(ByVal name As String, ByVal birthDate As Date)
   mName = name
   mBirthDate = birthDate
   Phone("home") = "555-1234"
   Phone("work") = "555-5678"
   mCounter += 1
End Sub
```
Code snippet from Person

mCounter 变量现在将维护一个值，指示应用程序生命周期内创建的 Person 对象总数。你可能希望添加一个属性过程以允许访问此值，方法是编写以下代码：

```vb
Public ReadOnly Property PersonCount() As Integer
Get
Return mCounter
End Get
End Property
```
Code snippet from Form1

请注意，你正在创建一个返回共享变量值的常规属性，这完全可以接受。如稍后所示，你也可以创建一个共享属性来返回该值。

你现在可以按如下方式编写代码来使用该类：

```vb
Dim myPerson As Person
myPerson = New Person()
myPerson = New Person()
myPerson = New Person()
MessageBox.Show(myPerson.PersonCount)
```
Code snippet from Form1

结果显示将显示 3，因为你创建了 Person 类的三个实例。你还需要在对象销毁后递减计数器。

### 共享方法

你不仅可以跨类的所有实例共享变量，还可以共享方法。与属于每个特定对象的常规方法或属性不同，共享方法或属性在类的所有实例中都是通用的。这种方法有几个影响。

首先，由于共享方法不属于任何特定对象，因此它们无法访问任何对象的实例变量。在共享方法中可用的唯一变量是共享变量、传递给方法的参数，或在方法内部局部声明的变量。如果你尝试在共享方法中访问实例变量，将会收到编译器错误。

此外，由于共享方法实际上是类的一部分，而不是任何对象的一部分，你可以编写代码直接从类调用它们，而无需先创建类的实例。

例如，常规实例方法是从对象调用的：

```vb
Dim myPerson As New Person()
myPerson.Walk(42)
```

但是，共享方法可以直接从类本身调用，而无需先声明类的实例：

```vb
Person.SharedMethod()
```

这省去了仅为了调用方法而创建对象的麻烦，对于作用于共享变量的方法或仅作用于通过参数传递的值的方法非常合适。你也可以像常规方法一样从对象调用共享方法。共享方法很灵活，可以在创建类实例之前或之后调用。

要创建共享方法，你再次使用 Shared 关键字。例如，之前创建的 PersonCount 属性可以轻松更改为共享方法：

```vb
Public Shared ReadOnly Property PersonCount() As Integer
    Get
        Return mCounter
    End Get
End Property
```

Code snippet from Form1

由于此属性返回共享变量的值，将其实现为共享方法完全可以接受。有了这一更改，你现在可以确定创建了多少个 Person 对象，而无需先实际创建 Person 对象：

```vb
MessageBox.Show(CStr(Person.PersonCount()))
```

另一个示例，在 Person 类中你可以创建一个比较两个人年龄的方法。使用以下代码添加一个共享方法：

```vb
Public Shared Function CompareAge(ByVal person1 As Person, _
    ByVal person2 As Person) As Boolean
    Return person1.Age > person2.Age
End Function
```

Code snippet from Form1

此方法仅接受两个参数——每个都是 Person——如果第一个比第二个年长，则返回 true。使用 Shared 关键字表示，此方法不需要 Person 类的特定实例即可供你使用。

在此代码中，你正在对两个独立对象（即作为参数传递给方法的对象）调用 Age 属性。重要的是要认识到，你并未在方法中直接使用任何实例变量；相反，你接受两个对象作为参数，并在这些对象上调用方法。要使用此方法，你可以直接从类调用它：

```vb
If Person.CompareAge(myPerson1, myPerson2) Then
```

或者，你也可以从任何 Person 对象调用它：

```vb
Dim myPerson As New Person()
```

```vb
If myPerson.CompareAge(myPerson1, myPerson2) Then
```

无论哪种方式，你都在调用同一个共享方法，无论是从类还是从类的特定实例调用，都会获得相同的行为。

### 共享属性

与其他类型的方法一样，你也可以拥有共享属性方法。属性遵循与常规方法相同的规则。它们可以与共享变量交互，但不能与成员变量交互。它们还可以调用其他共享方法或属性，但不能在不先创建类实例的情况下调用实例方法。你可以使用以下代码向 Person 类添加一个共享属性：

```vb
Public Shared ReadOnly Property RetirementAge() As Integer
    Get
        Return 62
    End Get
End Property
```

Code snippet from Person

