
static void Main()
{
    var p = new Program();
    p.Run();
}

在 Run 方法中，创建了一个 RegistrationBuilder 实例。此类型用于定义导出和导入的约定。使用示例代码，为所有从接口 ICalculator 派生的类型定义了导出，并且导出的类型是 ICalculator，通过调用方法 conventions.ForTypesDerivedFrom<ICalculator>().Export<ICalculator>() 实现。这类似于将特性 Export(typeof(ICalculator)) 应用于所有实现接口 ICalculator 的类型。为了将导出的类型映射到计算器属性，使用了 ForType<Program>().SelectProperty(p => p.Calculator).ExportProperty()。如你所见，属性 Calculator 被映射到之前的示例中，创建了一个 DirectoryCatalog 以查找特定目录中的部件。DirectoryCatalog 的构造函数允许传递 RegistrationBuilder 以提供关于约定的信息。目录中的搜索通过调用 CompositionService 的 SatisfyImportOnce 方法开始。通过此方法调用，属性 Calculator 被赋值，现在可以调用 Calculator 的方法：

```
public void Run()
{
    var conventions = new RegistrationBuilder();
    conventions.ForTypesDerivedFrom<ICalculator>().Export<ICalculator>();
    conventions.ForTypes<Program>().ImportProperty<Calculator>(p => p.Calculator);
    var catalog = new DirectoryCatalog(
        Properties.Settings.Default.AddInDirectory, conventions);
    using (CompositionService service = catalog.CreateCompositionService())
    {
        service.SatisfyImportsOnce(this, conventions);
    }
    CalculatorLoop();
}
```

如你所见，RegistrationBuilder 是基于约定的部件注册和 MEF 的核心。它使用流式 API，并提供与特性一样的所有灵活性。约定可以通过 ForType 应用于特定类型，或者通过 ForTypesDerivedFrom 应用于从基类派生或实现接口的类型。ForTypesMatching 允许指定灵活的谓词。例如，ForTypesMatching(t => t.Name.EndsWith("Controller")) 将约定应用于所有名称以 Controller 结尾的类型。

用于选择类型的方法返回一个 PartBuilder。使用 PartBuilder，可以定义导出和导入，以及应用元数据。PartBuilder 提供多种方法来定义导出：Export 用于导出特定类型，ExportInterfaces 用于导出接口列表，ExportProperties 用于导出属性。使用导出方法导出多个接口或属性时，可以应用谓词来进一步定义选择。同样的规则适用于使用 ImportProperty、ImportProperties 和 SelectConstructors 导入属性或构造函数。

简要了解了使用特性和约定两种方式使用 MEF 之后，下一节将通过使用 WPF 应用程序来承载加载项，深入探讨细节。

## 定义契约

以下示例应用程序扩展了第一个应用程序。承载应用程序是一个 WPF 应用程序，它加载用于计算功能的计算器加载项，以及将自己的用户界面带入宿主的其他加载项。

> 注意 有关编写 WPF 应用程序的更多信息，请参见第 35 章“核心 WPF”和第 36 章“使用 WPF 的业务应用程序”。

对于计算，使用了之前定义的相同契约：ICalculator 和 IOperation。此示例中添加了另一个契约，ICalculatorExtension。此接口定义了承载应用程序可以使用的 UI 属性。此属性的 get 访问器返回一个 FrameworkElement。这使得加载项可以返回任何从 FrameworkElement 派生的 WPF 元素，以在宿主应用程序中显示为用户界面（代码文件 WPF Calculator/CalculatorContract/ICalculator.cs）：

```
using System.Windows;
namespace Wrox.ProCSharp.MEF
{
    public interface ICalculatorExtension
    {
        public FrameworkElement UI { get; }
    }
}
```

.NET 接口用于消除实现接口的一方与使用接口的一方之间的依赖。这样一来，.NET 接口也是 MEF 的良好契约，用于消除承载应用程序和加载项之间的依赖。如果接口定义在单独的程序集中（如 CalculatorContract 程序集），则承载应用程序和加载项没有直接依赖。相反，承载应用程序和加载项仅引用契约程序集。

从 MEF 的角度来看，根本不需要接口契约。契约可以是一个简单的字符串。为了避免与其他契约冲突，字符串的名称应包含命名空间名称——例如，Wrox.ProCSharp.MEF.SampleContract，如以下代码片段所示。在这里，类 Foo 使用 Export 特性进行导出，并向特性传递字符串而不是接口：

```
[Export("Wrox.ProCSharp.MEF.SimpleContract")]
public class Foo
{
    public string Bar()
    {
        return "Foo.Bar";
    }
}
```

使用字符串作为契约的问题是，类型提供的方法、属性和事件没有强类型定义。调用者要么需要对类型 Foo 的引用才能使用它，要么可以使用 .NET 反射来访问其成员。C# 4 的 dynamic 关键字使反射更易于使用，在这样的场景中非常有帮助。

承载应用程序可以使用 dynamic 类型来导入名为 Wrox.ProCSharp.MEF.SampleContract 的契约：

```
[Export("Wrox.ProCSharp.MEF.SimpleContract")]
public dynamic Foo { get; set; }
```

使用 dynamic 关键字后，现在可以使用 Foo 属性直接访问 Bar 方法。对该方法的调用在运行时解析：

```
string s = Foo.Bar();
```

> 注意 dynamic 类型在第 12 章“动态语言扩展”中解释。

## 导出部件

前一个示例展示了部件 SimpleCalculator，它导出带有所有方法和属性的类型 Calculator。以下示例也包含 SimpleCalculator，实现与之前显示的相同；并且还导出了另外两个部件，TemperatureConversion 和 FuelEconomy。这些部件为承载应用程序提供用户界面。

### 创建部件

名为 TemperatureConversion 的 WPF 用户控件库定义了如图 30-2 所示的用户界面。此控件提供摄氏度、华氏度和开尔文标度之间的转换。使用第一个和第二个组合框，可以选择转换源和目标。计算按钮开始转换并设置结果。

温度转换简单实现的用户界面。枚举 TempConversionType 定义了该控件可能的不同枚举值。枚举值通过在构造函数中设置用户控件的 DataContext 属性显示在两个组合框中。方法 ToCelsiusFrom 将参数 t 从其原始值转换为摄氏度。温度源类型通过第二个参数 TempConversionSource 定义。方法 FromCelsiusTo 将摄氏度值转换为选定的温度标度。方法 OnCalculate 是 Button.Click 事件的处理程序，并调用 ToCelsiusFrom 和 FromCelsiusTo 方法根据用户选择的转换类型执行转换（代码文件 WPF\Calculator\TemperatureConversion\TemperatureConversion.xaml.cs）：

![](img/9fdff676649c44eb6299d9627f96c2c3_934_0.png)

图 30-2

```
using System;
using System.Windows;
using System.Windows.Controls;
namespace Wrox.ProCSharp.MEF
{
    public enum TempConversionType
    {
        Celsius,
        Fahrenheit,
        Kelvin
    }
    public partial class TemperatureConversion : UserControl
    {
        public TemperatureConversion()
        {
            InitializeComponent();
            this.DataContext = Enum.GetNames(typeof(TempConversionType));
        }
    }
}
