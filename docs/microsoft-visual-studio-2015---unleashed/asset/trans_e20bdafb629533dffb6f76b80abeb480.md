

Employee 类中添加的其他构造函数。一个根据调用代码传入的 id 参数初始化 Employee 对象；另一个使用员工的电子邮件地址来初始化对象。

### C#

```
public Employee(int id)
{
    //init default values for the employee defined by
    the given ID
}
public Employee(string emailAddress)
{
    //init default values for the employee defined by
    the given email
}
```

### VB

```
Public Sub Employee(ByVal id As Integer)
    'init default values for the employee defined by the
    given ID
End Sub
Public Sub Employee(ByVal emailAddress As String)
    'init default values for the employee defined by the
    given email
End Sub
```

## 静态（VB 中为 Shared）成员和对象

有时，你不希望所有方法都具备类的完整行为。相反，你可能希望定义某些不属于类实例的方法。这些方法通常用于检索信息或计算值，但不属于特定对象。在这种情况下，你可以将整个类或仅类中的特定方法创建为静态（或在 Visual Basic 中为共享）方法。

当应用于方法时，Shared 和 static 关键字表示该方法可以在不创建包含它的类的实例的情况下调用。Shared 和 static 也可以在类级别定义。在这种情况下，你表示该类仅包含共享和静态方法，并且无法创建其实例。例如，你可能会向 Employee 类添加一个静态帮助器方法，以便在创建实例之前检查员工是否在系统中处于活动状态。此声明如下所示。

### C#

```
public static bool IsActive(string emailAddress)
{
    //check to see if an employee has been added to the
    system
}
```

### VB

单击此处查看代码图像

```
Public Shared Function IsActive(ByVal emailAddress As
String) As Boolean
	'check to see if an employee has been added to the
	system
End Function
```

## 枚举

枚举使你能够创建一组命名值，以帮助提高代码的可读性。枚举中的每个项都是一个唯一的数值（byte、sbyte、short、ushort、int、uint、long 或 ulong）。请注意，默认值为 int。你可以按名称而不是实际值来传递枚举值。这样一来，你的代码就不依赖于任意的“魔法”数字。相反，代码是合理且易读的。

你使用 enum 关键字创建枚举。例如，你可能会向 Employee 类添加一个枚举，以存储员工的雇佣状态。这样，你就可以在代码中根据员工的具体状态做出决策。要定义此枚举，请将以下代码添加到 Employee 类中。

### C#

```
enum EmploymentStatus
{
	Salaried,
	Hourly,
	Contract,
	Other
}
```

### VB

```
Enum EmploymentStatus
	Salaried
	Hourly
	Contract
	Other
End Enum
```

## 继承

你可以基于现有类定义一个新类，这称为继承。你使用继承来扩展（或添加到）基类的功能。扩展基类的类被认为是从另一个类派生其功能。也就是说，它们包含基类的所有功能，加上添加到新类的任何其他功能。

在 Visual Basic 中，你使用 Inherits 关键字指示继承；在 C# 中，你在新类名称后添加冒号和基类名称。例如，假设你实现一个从 Employee 派生的 Manager 类。Manager 类包含 Employee 的所有成员，但可能会添加特定于 Manager 的特殊属性和方法。你按如下方式定义此新类。

### C#

```
class Manager: Employee
{
}
```

### VB

```
Public Class Manager
Inherits Employee

End Class
```

请注意，你实际上可以定义一个无法创建的基类。相反，它仅存在以作为新类的基础。其他类可以从它派生，但你无法仅创建基类的直接实例。这是通过在类定义前添加 MustInherit（VB）或 abstract（C#）关键字来完成的。关键字 NotInheritable（VB）或 sealed（C#）表示该类不能用作新类的基础。

## 注意

> .NET 程序员只能从单个类派生。他们不能从多个基类继承。但是，他们可以实现多个接口（如下文所述）。

## 重写行为

在设计类时，请考虑其他开发人员可能如何扩展它们。你的类可能会作为将来派生类的基类。如果是这种情况，你还可以考虑希望允许派生类重写的基类功能（如果有）。例如，派生类可以实现你基类方法的新版本。此过程在面向对象编程中通常称为多态性。

要更改基类的数据或行为，你可以向基类添加内容，也可以重写基类的现有成员。后者为你新类中的同一函数提供了替代行为。你决定基类的哪些成员可用于重写。你可以通过将它们标记为 virtual（VB 中为 Overridable）成员来实现；这表示派生类可以重写你的基类功能。

例如，假设你希望在 Employee 用作 Manager 类的基类时，能够重写 Employee 类的 CalculateYearlyCost 方法。在这种情况下，Manager 的计算与 Employee 不同。因此，你将 Employee 类中的方法标记为 virtual（C#）或 Overridable（VB），如下所示。

### C#

单击此处查看代码图像

```
public class Employee
{
public virtual float CalculateYearlyCost()
{
}
}
```

### VB

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_130_0.png)

```
Public Class Employee
    Public Overridable Function CalculateYearlyCost() As
        Single
    End Function
End Class
```

然后，你可以在派生类中重写此方法。你可以使用 override（C#）或 Overrides（VB）关键字来实现。如果需要，仍可以使用 base（C#）或 MyBase（VB）关键字调用基类上的方法。以下示例说明了这一点。

### C#

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_130_1.png)

```
class Manager : Employee
{
    public override float CalculateYearlyCost()
    {
        //add new functionality, access underlying method
        using base keyword
    }
}
```

### VB

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_130_2.png)

```
Public Class Manager
    Inherits Employee

    Public Overrides Function CalculateYearlyCost() As
        Single
        'add new functionality, access underlying method
        using MyBase
    End Function
End Class
```

## 隐藏成员

重写基类功能的第二种方法是使用 new（C#）或 Shadows（VB）关键字重新定义基类方法。以这种方式重写会隐藏基类成员。但是，如果派生类的实例被向下转换为基类的实例，则仍会调用基类成员。这种重写类型称为按名称隐藏。例如，你可以将 C# 关键字 override 替换为 new，或将 VB 的 Overrides 替换为 Shadows，以实现这种行为。

你需要小心隐藏成员与重写之间的区别，因为向下转换可能经常发生。例如，你可能正在处理一组 `Employee` 对象（有些是 `Manager` 类型，有些是 `Employee` 类型）。如果使用基类遍历列表（对每个员工），则根据你是隐藏了成员（在这种情况下，将调用基类方法）还是重写了成员（在这种情况下，将调用派生类方法），`Manager` 类上将调用不同的方法。

## 重载成员

你还可以创建同一过程的多个版本。过程的所有版本都可以定义在同一个类中，或者你可以在基类中定义几个版本，在派生类中定义其他版本。当你需要保留过程名称，但需要创建各自采用不同参数的不同版本时，这很有用。创建过程的多个版本称为重载或按签名隐藏（如方法的调用签名）。

重载方法必须遵循旨在使每个重载与其他所有重载有所不同的规则。当然，每个重载都有相同的名称。但是，你必须更改方法接受的参数数量、一个或多个参数的数据类型或参数的顺序。通过更改一项或多项内容来创建有效的重载，以使重载签名唯一。请注意，更改返回类型（如果方法返回值）不足以创建重载；仅更改参数修饰符也不足以创建重载。

例如，假设你正在创建一个方法，用于返回员工剩余的休假天数。你可能允许此方法的用户获取当年的剩余休假天数、指定月份的剩余休假天数，或指定月份和年份的剩余休假天数。在这种情况下，你的方法的用户将看到一个具有多个重载的单一方法。你按类似于以下代码的方式实现此重载。

### C#

单击此处查看代码图像

```
public short GetVacationUsed()
{
    //returns all vacation used in the current year
}

public short GetVacationUsed(short monthNumber)
{
    //returns all vacation used in the given month of
the current year
}

public short GetVacationUsed(short monthNumber, short
year)
{
    //returns all vacation used in the given month and
year
}
```

### VB

