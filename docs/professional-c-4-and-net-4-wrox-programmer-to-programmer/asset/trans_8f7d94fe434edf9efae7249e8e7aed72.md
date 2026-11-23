

你已经了解了 MEF 架构中的导入、导出和目录。现在，让我们通过使用 WPF 应用程序来承载加载项，深入了解 MEF 的详细信息和不同选项。

## 契约

以下示例应用程序扩展了第一个应用程序。宿主应用程序是一个 WPF 应用程序，它加载计算器加载项以实现计算功能，以及其他将各自用户界面带入宿主的加载项。

> 要了解有关编写 WPF 应用程序的更多信息，可以阅读第 35 章“核心 WPF”和第 36 章“使用 WPF 的业务应用程序”。

对于计算，使用了之前定义的相同契约：ICalculator 和 IOperation。另一个契约是 ICalculatorExtension。此接口定义了 Title 和 Description 属性，宿主应用程序可以使用这些属性。GetUI() 方法返回一个 FrameworkElement，允许加载项返回任何派生自 FrameworkElement 的 WPF 元素，以在宿主内显示为用户界面。

```
using System.Windows;
namespace Wrox.ProCSharp.MEF
{
    public interface ICalculatorExtension
    {
        string Title { get; }
        string Description { get; }
        FrameworkElement GetUI();
    }
}
```

代码片段 CalculatorContract/CalculatorExtension.cs

.NET 接口在宿主应用程序和加载项之间构建了良好的契约。如果接口定义在单独的程序集中（如 CalculatorContract 程序集），则宿主应用程序和加载项之间没有直接依赖。相反，宿主应用程序和加载项仅引用契约程序集。

从 MEF 的角度来看，根本不需要接口契约。契约可以是一个简单的字符串。为了避免与其他契约冲突，字符串名称应包含命名空间名称，例如 Wrox.ProCSharp.MEF.SampleContract，如以下代码片段所示。在此，类 Foo 通过使用 Export 特性并向特性传递字符串（而不是接口）来导出。

```
[Export("Wrox.ProCSharp.MEF.SampleContract")]
public class Foo
{
    public string Bar()
    {
        return "Foo.Bar";
    }
}
```

将契约用作字符串的问题是，该类型提供的方法、属性和事件未被强类型定义。调用者要么需要对类型 Foo 的引用才能使用它，要么可以使用 .NET 反射来访问其成员。C# 4 的 dynamic 关键字使反射更易于使用，在该类场景中非常有帮助。

宿主应用程序可以使用 dynamic 类型来导入名为 Wrox.ProCSharp.MEF.SampleContract 的契约：

```
[Import(typeof(Wrox.ProCSharp.MEF.SampleContract))]
public dynamic Foo { get; set; }
```

使用 dynamic 关键字后，现在可以使用 Foo 属性直接访问 Bar() 方法。对该方法的调用在运行时解析：

```
string s = Foo.Bar();
```

> dynamic 类型在第 12 章“动态语言扩展”中进行了说明。

契约名称和接口也可以结合使用，以定义仅当接口和契约名称都相同时才使用该契约。这样，你可以为不同的契约使用相同的接口。

## 导出

在前面的示例中，你看到了名为 SimpleCalculator 的部件，它导出了带有所有方法和属性的 Calculator 类型。以下示例也包含 SimpleCalculator，实现与之前所示相同。此处使用的另一个部件是名为 TemperatureConversion 的 WPF 用户控件库，它定义了用户界面，如图 28-2 所示。该控件提供摄氏度、华氏度和开尔文标度之间的转换。使用第一个和第二个组合框选择温度标度。使用第一个文本框，计算器按钮启动计算以执行转换。

![](img/70ec1e507fa16a933b9a183760a019c9_816_0.png)

该用户控件具有温度转换的简单实现。枚举 TempConversionType 定义了该控件可能的不同转换。枚举值通过在构造函数中设置用户控件的 DataContext 属性，显示在两个组合框中。ToCelsiusFrom() 方法将参数 t 从其原始值转换为摄氏度。温度源类型通过第二个参数 TempConversionType 定义。FromCelsiusTo() 方法将摄氏度值转换为所选温度标度。OnCalculate() 方法是 Button.Click 事件的处理程序，它调用 ToCelsiusFrom() 和 FromCelsiusTo() 方法，根据用户选择的转换类型执行转换。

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
}

public partial class TemperatureConversion : UserControl
{
    public TemperatureConversion()
    {
        InitializeComponent();
        this.DataContext = Enum.GetNames(typeof(TempConversionType));
    }

    private double ToCelsiusFrom(double t, TempConversionType conv)
    {
        switch (conv)
        {
            case TempConversionType.Celsius:
                return t;
            case TempConversionType.Fahrenheit:
                return (t - 32) / 1.8;
            case TempConversionType.Kelvin:
                return (t - 273.15);
            default:
                throw new ArgumentException("invalid enumeration value");
        }
    }

    private double FromCelsiusTo(double t, TempConversionType conv)
    {
        switch (conv)
        {
            case TempConversionType.Celsius:
                return t;
            case TempConversionType.Fahrenheit:
                return (t * 1.8) + 32;
            case TempConversionType.Kelvin:
                return t + 273.15;
            default:
                throw new ArgumentException("invalid enumeration value");
        }
    }

    private void OnCalculate(object sender, System.Windows.RoutedEventArgs e)
    {
        try
        {
            TempConversionType from;
            TempConversionType to;
            if (Enum.TryParse<TempConversionType>(
                (string)TempConversionFrom.SelectedValue, out from) &&
                Enum.TryParse<TempConversionType>(
                (string)comboTo.SelectedValue, out to))
            {
                double result = FromCelsiusTo(
                    ToCelsiusFrom(double.Parse(TextInput.Text), from), to);
                textOutput.Text = result.ToString();
            }
        }
        catch (FormatException ex)
        {
            MessageBox.Show(ex.Message);
        }
    }
}
```

到目前为止，此控件只是一个简单的 WPF 用户控件。要创建 MEF 部件，类 TemperatureCalculatorExtension 使用 Export 特性进行导出。该类实现 ICalculatorExtension 接口，提供 Title 和 Description 信息，并从 GetUI() 方法返回 UserControl TemperatureConversion。

```
using System.ComponentModel.Composition;
using System.Windows;

namespace Wrox.ProCSharp.MEF
{
    [Export(typeof(ICalculatorExtension))]
    public class TemperatureCalculatorExtension : ICalculatorExtension
    {
        public string Title
        {
            get { return "Temperature Conversion"; }
        }

        public string Description
        {
            get { return "Convert Celsius to Fahrenheit and " +
                "Fahrenheit to Celsius"; }
        }

        public FrameworkElement GetUI()
        {
            return new TemperatureConversion();
        }
    }
}
```

代码片段 TemperatureConversion/TemperatureCalculatorExtension.cs

另一个实现 ICalculatorExtension 接口的用户控件是 FuelEconomy。使用此控件可以计算每加仑英里数或每100公里升数。

```
using System.Collections.Generic;
using System.Windows;
using System.Windows.Controls;

namespace Wrox.ProCSharp.MEF
{
    public partial class FuelEconomyOC : UserControl
    {
        private List<FuelEconomyType> FuelEcoTypes;

        public FuelEconomyOC()
        {
            InitializeComponent();
            InitializeFuelEcoTypes();
        }

        private void InitializeFuelEcoTypes()
        {
            var t1 = new FuelEconomyType
            {
                Id = "lpg",
                Text = "l/100 km",
                DistanceText = "Distance (kilometers)",
                FuelText = "Fuel used (liters)"
            };
            var t2 = new FuelEconomyType
```

