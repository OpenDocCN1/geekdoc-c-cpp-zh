

{
    public SpeedExportAttribute(string contractName, Type contractType)
        : base(contractName, contractType) { }
    public Speed Speed { get; set; }
}
}
code snippet CalculatorUtils/ExportAttribute.cs

![](img/70ec1e507fa16a933b9a183760a019c9_823_0.png)

使用导出的 Add() 方法后，现在可以使用 SpeedExport 特性来代替 Export 和 ExportMetadata 特性：

```
[SpeedExport("Add", typeof(Func<double, double, double>), Speed=Speed.Fast)]
public double Add(double x, double y)
{
    return x + y;
}
code snippet Operations/Operations.cs
```

对于导入，需要一个包含所有元数据的接口。这样就可以访问强类型功能。由 SpeedExport 特性定义的功能仅限于速度。接口 ISpeedCapabilities 使用与 SpeedExport 特性相同的枚举类型 Speed 来定义属性 Speed：

```
namespace Wrox.ProCSharp.MEF
{
    public interface ISpeedCapabilities
    {
        Speed Speed { get; }
    }
}
code snippet CalculatorUtils/ISpeedCapabilities.cs
```

现在可以使用接口 ISpeedCapabilities 来更改导入的定义，而不再使用先前定义的字典：

```
[ImportMany("Add", typeof(Func<double, double, double>))]
public Lazy<Func<double, double, double>, ISpeedCapabilities>[]
AddMethods { get; set; }
code snippet SimpleCalculator/Calculator.cs
```

使用导入项后，现在可以直接使用接口 ISpeedCapabilities 的 speed 属性：

```
foreach (var addMethod in AddMethods)
{
    if (addMethod.Metadata.Speed == Speed.Fast)
        result = addMethod.Value(operands[0], operands[1]);
}
```

## 导入

现在让我们了解如何在 WPF 承载应用程序中使用 WPF 用户控件。承载应用程序的设计视图如图 28-3 所示。应用程序 WPF Calculator 是一个 WPF 应用程序，它加载实现了接口 ICalculator 和 IOperation 的功能计算器加载项，以及加载实现了接口 ICalculatorExtension 的带有用户界面的加载项。要连接到部件的导出项，需要导入项

![](img/70ec1e507fa16a933b9a183760a019c9_824_0.png)

### 图 28-3

导入项连接到导出项。使用导出部件时，需要导入项来建立连接。使用 Import 特性，可以连接到单个导出项。如果需要加载多个加载项，则需要 ImportMany 特性，并且需要将其定义为数组类型或 IEnumerable<T>。由于承载计算器应用程序允许加载许多实现了接口 ICalculatorExtension 的计算器扩展，因此类 CalculatorExtensionImport 定义了类型为 IEnumerable<ICalculatorExtension> 的属性 CalculatorExtensions，以加载所有计算器扩展部件。

```
using System.Collections.Generic;
using System.ComponentModel.Composition;

namespace Wrox.ProCSharp.MEF
{
    public class CalculatorExtensionImport
    {
        [ImportMany(AllowRecomposition=true)]
        public IEnumerable<ICalculatorExtension> CalculatorExtensions { get; set; }
    }
}
```

code snippet WPF/Calculator/CalculatorExtensionImport.cs

Import 和 ImportMany 特性允许使用 ContractName 和 ContractType 将导入项映射到导出项。可以使用这些特性设置的其他属性是 AllowRecomposition 和 RequiredCreationPolicy。AllowRecomposition 允许在应用程序运行时动态映射到新的导出项，并允许卸载导出项。使用 RequiredCreationPolicy，可以选择部件在请求者之间是共享 (CreationPolicy.Shared) 还是不共享 (CreationPolicy.NonShared)，或者策略是否应由容器定义 (CreationPolicy.Any)。

要查看所有导入是否成功，可以实现接口 IPartImportsSatisfiedNotification。该接口仅定义一个方法 OnImportsSatisfied()，当类的所有导入成功时会调用该方法。在 CalculatorImport 类中，该方法会触发 ImportsSatisfied 事件：

```
using System;
using System.ComponentModel.Composition;
using System.Windows.Controls;

namespace Wrox.ProCSharp.MEF
{
    public class CalculatorImport : IPartImportsSatisfiedNotification
    {
        public event EventHandler<ImportEventArgs> ImportsSatisfied;

        [Import(typeof(Calculator))]
        public ICalculator Calculator { get; set; }

        public void OnImportsSatisfied()
        {
            if (ImportsSatisfied != null)
            {
                ImportsSatisfied(this, new ImportEventArgs {
                    StatusMessage = "Calculator import successful" });
            }
        }
    }
}
code snippet WPFcalculator/CalculatorImport.cs
```

CalculatorImport 的事件在创建 CalculatorImport 时连接到一个事件处理程序，以将消息写入 TextBlock 以显示状态信息：

```
private void InitializeContainer()
{
    var catalog = new DirectoryCatalog(
        Properties.Settings.Default.AddInDirectory);
    container = new CompositionContainer(catalog);
    CalculatorImport = new CalculatorImport();
    calculatorImport.ImportsSatisfied += (sender, e) =>
    {
        textStatus.Text += String.Format("{0}\n", e.StatusMessage);
    };
    container.ComposeParts(calculatorImport);
    InitializeOperations();
}
```

code snippet WPFcalculator/MainWindow.xaml.cs

## 部件的延迟加载

默认情况下，部件是从容器加载的，例如，通过在 CompositionContainer 上调用扩展方法 ComposeParts()。借助 Lazy<T> 类，部件可以在首次访问时加载。类型 Lazy<T> 允许延迟实例化任何类型 T，并定义属性 IsValueCreated 和 Value。IsValueCreated 是一个布尔值，用于返回包含的类型 T 是否已实例化的信息。Value 在首次访问时初始化包含的类型 T 并返回实例。

加载项的导入可以声明为 Lazy<T> 类型，如 Lazy<T>Calculator 示例所示。

```
[Import(typeof(ICalculator))]
public Lazy<ICalculator> Calculator { get; set; }
```

code snippet WPFcalculator/CalculatorImport.cs

调用导入的属性时，也需要对 Lazy<T> 类型的 Value 属性进行一些更改才能访问。CalculatorImport 是 CalculatorImport 类型的变量。Calculator 属性返回 Lazy<Calculator>。Value 属性会延迟实例化导入的类型并返回 ICalculator 接口，现在可以调用 GetOperations() 方法来获取计算器加载项支持的所有操作。

```
private void InitializeOperations()
{
    Contract.Requires(calculatorImport != null);
    Contract.Requires(calculatorImport.Calculator != null);

    var operators = calculatorImport.Calculator.Value.GetOperations();
    foreach (var op in operators)
    {
        var b = new Button();
        b.Width = 40;
        b.Height = 30;
        b.Margin = op.Thickness;
        b.Content = new Name();
        b.Padding = new Thickness(4);
        b.Tag = op;
        b.Click += new RoutedEventHandler(DefineOperation);
        listOperators.Items.Add(b);
    }
}
```

code snippet WPFcalculator/MainWindow.xaml.cs

## 容器和导出提供程序

部件的导入借助容器来完成。承载部件的类型定义在命名空间 System.ComponentModel.Composition.Hosting 中。类 CompositionContainer 是部件的容器。在此类的构造函数中，可以分配多个 ExportProvider 对象，以及一个 ComposablePartCatalog。目录是部件的来源，将在下一节中讨论。导出提供程序允许使用重载的 GetExport<T>() 方法以编程方式访问所有导出项。导出提供程序用于访问目录，而 CompositionContainer 本身也是一个导出提供程序。这样就可以将容器嵌套在其他容器中。

当调用 Compose() 方法时加载部件（如果它们不是延迟加载的）。到目前为止，我们一直使用 ComposePart() 方法，如 InitializeContainer() 方法所示：

```
private void InitializeContainer()
{
    catalog = new DirectoryCatalog(
        Properties.Settings.Default.AddInDirectory);
    container = new CompositionContainer(catalog);
    calcImport = new CompositionImport();
    calcImport.ImportsSatisfied += (sender, e) =>
    {
        textStatus.Text += String.Format("{0}\n", e.StatusMessage);
    };
    container.ComposeParts(calcImport);
}
InitializeOperations();
```

code snippet WPFcalculator/MainWindow.xaml.cs

ComposePart() 是一个与类 AttributedModelServices 定义的扩展方法。该类提供使用特性和 .NET 反射来访问部件信息并将部件添加到容器中的方法。不使用此扩展方法，可以使用 CompositionContainer 的 Compose() 方法。Compose() 方法与类 CompositionBatch 配合使用。CompositionBatch 可用于定义应添加到容器中的部件以及应从容器中移除的部件。方法 AddPart() 和 RemovePart() 有重载，可以添加带有特性的部件（calcImport 是 CalculatorImport 类的实例，包含 Import 特性）或派生自基类 ComposablePart 的部件。

```
var batch = new CompositionBatch();
batch.AddPart(calcImport);
container.Compose(batch);
```

承载应用程序 WPF Calculator 加载两种不同类型的部件。第一个部件实现了 ICalculator 接口，并在先前显示的 InitializeContainer 方法中加载。实现了接口 ICalculatorExtension 的部件在 RefreshExtensions 方法中加载。Container.ComposeParts 从 CalculatorExtensionImport 类获取导入项并将其连接

