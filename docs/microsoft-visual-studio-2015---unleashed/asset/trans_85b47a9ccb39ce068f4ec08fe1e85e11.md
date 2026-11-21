

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_132_0.png)

```vb
Public Function GetVacationUsed() As Short
'returns all vacation used in the current year
End Function
```

```vb
Public Function GetVacationUsed(ByVal monthNumber As Short) As Short
'returns all vacation used in the given month of the
current year
End Function
```

```vb
Public Function GetVacationUsed(ByVal monthNumber As Short,
ByVal year As Short) _
As Short
'returns all vacation used in the given month and
year
End Function
```

## 定义接口契约

接口用于定义类契约。接口不包含任何实际的功能代码。相反，它指示另一个类必须实现的代码的通用结构。这使您可以创建通用契约并在多个对象中使用这些契约。然后，您可以信任每个实现接口的类都会完全实现，遵循接口的轮廓。

接口可以定义不同类型的类成员，包括属性、方法、事件等，但不包括字段或构造函数。要创建接口，请使用 `Interface` 关键字。例如，假设您想为人员定义一个基本接口。那么 `Employee` 类可能需要实现此接口。其他类（如 `User` 和 `Customer`）也可能实现相同的接口。以下显示了如何定义此接口的示例。

## C#

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_132_1.png)

```csharp
interface IPerson
{
string Name { get; set; }
DateTime DateOfBirth { get; set; }
string EyeColor { get; set; }
short HeightInInches { get; set; }
}
```

## VB

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_132_2.png)

```vb
Public Interface IPerson
Property Name As String
Property DateOfBirth As DateTime
Property EyeColor As String
Property HeightInInches As Short
End Interface
```

您通过将接口添加到打算实现接口的类的类定义中来实现接口。在 Visual Basic 中，这是通过在类定义下添加 `Implements` 关键字来完成的（类似于继承）。在 C# 中，您以指示基类的相同方式将接口添加到类定义中（使用冒号）。您可以用逗号分隔多个已实现的接口。

### 注意

当您想要定义基类的结构但不打算实现任何基础功能时，会实现接口。如果您有要为其提供扩展的通用基础功能，则应考虑使用继承和抽象基类。

## 创建结构

迄今为止，我们一直在讨论编程类。.NET 程序员可用的另一种类型称为结构。结构与类类似；它们可以包含属性、字段、枚举和方法。它们可以实现接口，并可以有一个或多个构造函数。主要区别在于 .NET 如何管理结构。

结构被视为值类型。这意味着使用结构时，整个类实例作为值而不是引用进行传递。类是引用类型。当您使用类实例并在应用程序中传递它时，您实际上是在传递对类实例的引用。结构则不然。这也改变了 .NET 管理结构和类所使用内存的方式。结构使用栈分配，而类由垃圾回收器在堆上管理。为了让 .NET 开发者更好地理解这一点，假设您有一个 `Employee` 类的实例。该实例可能在一个对象内创建并传递给另一个对象的方法。如果第二个对象对 `Employee` 实例进行更改，则该更改会反映在所有维护对该实例引用的对象中。但是，如果这是一个结构，则会传递该对象的副本，更改将隔离到每个副本中。

类和结构之间还有其他区别。首先，结构是密封的；也就是说，它们不能被继承。它们还有一个隐式公共构造函数，不能重新定义。出于这些原因，当您需要一个轻量级容器来存储数据值且不需要引用类型的功能时，结构最适合使用。结构常用于定义小型自定义数据类型，从而减少触发垃圾回收的可能性。

定义结构与定义类非常相似。但是，您不使用 `class` 关键字，而是使用 `struct`（C#）或 `Structure`（VB）。例如，假设您想定义一个表示工资单的数据类型。您可以创建一个结构来保存此信息。以下显示了一个示例。

## C#

单击此处查看代码图像

```csharp
public struct PayCheck
```

```csharp
{
private double _amount;
public double Amount
{
get { return _amount; }
}
//add additional structure elements ...
}
```

## VB

单击此处查看代码图像

```vb
Public Structure Paycheck
Private _amount As Double
Public ReadOnly Property Amount() As Double
Get
Return _amount
End Get
End Property
'additional structure elements ...
End Structure
```

## 使用命名空间组织代码

命名空间用于将特定于公司、应用程序或给定库的代码分组。命名空间帮助 .NET 程序员解决类和方法的命名冲突。例如，您不能在同一命名空间中拥有两个同名的类，因为这会混淆 .NET 运行时和开发人员。相反，您的类名在命名空间内是唯一的。

您在代码顶部使用关键字 `namespace` 声明命名空间。或者，您可以在项目属性中设置默认命名空间。这样，您就不必在每个代码文件中看到外部命名空间定义。定义命名空间的常见做法是使用公司名称，后跟正在编写的应用程序，然后可能是代码所属的库。例如，您可以为 Employee 类定义如下的命名空间分组。

## C#

单击此处查看代码图像

```csharp
namespace MyApplication.UserLibrary
{
public class Employee
{
}
}
```

## VB

单击此处查看代码图像

```vb
Namespace MyApplication.UserLibrary
    Public Class Employee
    End Class
End Namespace
```

您不必在项目中的每个代码文件顶部添加此命名空间信息。这可能会变得冗余且容易出错，因为开发人员可能会忘记包含命名空间定义。作为替代方案，您可以使用项目属性窗口为整个项目设置根命名空间。（右键单击项目文件并选择“属性”。）图 3.1 显示了一个示例。在 C# 和 VB 中，体验类似。请注意，您可以在此处定义根命名空间，并根据需要在代码中添加其他命名空间分组。当然，这些额外的命名空间定义位于根命名空间内。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_135_0.png)

图 3.1 使用应用程序属性在项目级别设置根命名空间。

您通过使用命名空间的完全限定定义来访问命名空间内的代码。例如，.NET 根命名空间是 System。如果要访问 String 类，则需使用 System.String。这对您的代码也适用。要访问 GetVacationUsed 方法，您可以按如下方式调用。

单击此处查看代码图像

```csharp
MyCompany.MyApplication.UserLibrary.Employee emp =
    new MyCompany.MyApplication.UserLibrary.Employee();
short usedVaca = emp.GetVacationUsed();
```

如您所见，使用完全限定命名空间访问代码在输入和阅读代码方面可能很麻烦。幸运的是，您可以在代码中导入命名空间（在 C# 中使用 `using` 语句）。这使您无需为使用的每个类型完全限定。相反，编译器根据您导入的命名空间解析类名。当然，命名空间本身仍然需要，以防止编译器中出现歧义。导入命名空间还有助于将 IntelliSense 精简到这些导入的库中。

在大多数情况下，导入的命名空间不会出现冲突。给定库中的类型名称通常足够不同，不会重叠。如果名称确实重叠，您可以添加限定符以消除冲突。

您使用 `using` 语句（C#）或 `Imports`（VB）关键字导入命名空间。例如，以下显示了导入到 Windows 窗体应用程序类文件中的命名空间。代码包括用于引用 `Employee` 类库的 `import` 语句。

## C#

单击此处查看代码图像

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using MyCompany.MyApplication.UserLibrary;

namespace TestHarnessCSharp
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void Form1_Load(object sender, EventArgs e)
        {
            Employee emp = new Employee();
            //do work
        }
    }
}
```

## VB

单击此处查看代码图像

```vb
Imports MyCompany.MyApplication.UserLibrary

Public Class Form1

    Private Sub Form1_Load(sender As Object, e As EventArgs) _
```

