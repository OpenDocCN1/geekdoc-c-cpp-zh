
{
    public SpeedExportAttribute(string contractName, Type contractType)
        : base(contractName, contractType) { }
    public Speed Speed { get; set; }
}
}
code snippet CalculatorUtils/ExportAttribute.cs

![](img/70ec1e507fa16a933b9a183760a019c9_823_0.png)

With the exported Add() method, now the SpeedExport attribute can be used instead of the Export and ExportMetadata attributes:

```
[SpeedExport("Add", typeof(Func<double, double, double>), Speed=Speed.Fast)]
public double Add(double x, double y)
{
    return x + y;
}
code snippet Operations/Operations.cs
```

For the import, an interface with all the metadata is required. This makes it possible to access the strongly typed capabilities. The capabilities that are defined by the attribute SpeedExport are just the speed. The interface ISpeedCapabilities defines the property Speed by using the same enumeration type Speed that was used with the SpeedExport attribute:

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

Now it's possible to change the definition of the import by using the interface ISpeedCapabilities instead of the dictionary defined earlier:

```
[ImportMany("Add", typeof(Func<double, double, double>))]
public Lazy<Func<double, double, double>, ISpeedCapabilities>[]
AddMethods { get; set; }
code snippet SimpleCalculator/Calculator.cs
```

Using the imports, the speed property of the interface ISpeedCapabilities, can now be used directly:

```
foreach (var addMethod in AddMethods)
{
    if (addMethod.Metadata.Speed == Speed.Fast)
        result = addMethod.Value(operands[0], operands[1]);
}
```

## IMPORTS

Now let's get into using the WPF User Controls with a WPF hosting application. The design view of the hosting application is shown in Figure 28-3. The application WPF Calculator is a WPF application that loads the functional calculator add-in, which implements the interfaces ICalculator and IOperation, and add-ins with user interfaces that implement the interface ICalculatorExtension. To connect to the exports of the parts, you need imports

![](img/70ec1e507fa16a933b9a183760a019c9_824_0.png)

### FIGURE 28-3

An import connects to an export. When using exported parts, an import is needed to make the connection. With the Import attribute, it's possible to connect to a single export. If more than one add-in should be loaded, the ImportMany attribute is required and needs to be defined as an array type or IEnumerable<T>. Because the hosting calculator application allows many calculator extensions that implement the interface ICalculatorExtension to be loaded, the class CalculatorExtensionImport defines the property CalculatorExtensions of type IEnumerable<ICalculatorExtension> to load all the calculator extension parts.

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

The Import and ImportMany attributes allow the use of ContractName and ContractType to map the import to an export. Other properties that can be set with these attributes are AllowRecomposition and RequiredCreationPolicy. AllowRecomposition allows dynamic mapping to new exports while the application is running, and also the unloading of exports. With RequiredCreationPolicy, you can choose if the parts should be shared (CreationPolicy.Shared) or not shared (CreationPolicy.NonShared) between requestors, or if the policy should be defined by the container (CreationPolicy.Any).

To see that all imports are successful, the interface IPartImportsSatisfiedNotification can be implemented. This interface just defines a single method, OnImportsSatisfied(), that is called when all imports of the class are successful. In the CalculatorImport class, the method fires an ImportsSatisfied event:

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

The event of the CalculatorImport is connected to an event handler on creation of the CalculatorImport to write a message to a TextBlock for displaying status information:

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

## Lazy Loading of Parts

By default, parts are loaded from the container, for example, by calling the extension method ComposeParts() on the CompositionContainer. With the help of the Lazy<T> class, parts can be loaded on first access. The type Lazy<T> allows the late instantiation of any type T and defines the properties IsValueCreated and Value. IsValueCreated is a Boolean that returns the information if the contained type T is already instantiated. Value initializes the contained type T on first access and returns the instance.

The import of an add-in can be declared to be of type Lazy<T>, as shown in the Lazy<T>Calculator example.

```
[Import(typeof(ICalculator))]
public Lazy<ICalculator> Calculator { get; set; }
```

code snippet WPFcalculator/CalculatorImport.cs

Calling the imported property also requires some changes to access the Value property of the Lazy<T> type. CalculatorImport is a variable of type CalculatorImport. The Calculator property returns Lazy<Calculator>. The Value property instantiates the imported type lazily and returns the ICalculator interface, where now the GetOperations() method can be invoked to get all supported operations from the calculator add-in.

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

## CONTAINERS AND EXPORT PROVIDERS

The import of parts happens with help of a container. The types for hosting parts are defined in the namespace System.ComponentModel.Composition.Hosting. The class CompositionContainer is the container for parts. In the constructor of this class, multiple ExportProvider objects can be assigned, as well as a ComposablePartCatalog. Catalogs are sources of parts and are discussed in the next section. Export providers allow you to access all exports programmatically with overloaded GetExport<T>() methods. An export provider is used to access the catalog, and the CompositionContainer itself is an export provider. This makes it possible to nest containers in other containers.

Parts are loaded when the Compose() method is invoked (if they are not lazy loaded). So far, we’ve always used the ComposePart() method, as shown in the InitializeContainer() method:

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

ComposePart() is an extension method defined with the class AttributedModelServices. This class provides methods that use attributes and .NET reflection to access part information and add parts to the container. Instead of using this extension method, the Compose() method of CompositionContainer can be used. The Compose() method works with the class CompositionBatch. A CompositionBatch can be used to define which parts should be added and which parts should be removed from the container. The methods AddPart() and RemovePart() have overloads where either an attributed part can be added (calcImport is an instance of the CalculatorImport class and contains Import attributes) or a part that derives from the base class ComposablePart.

```
var batch = new CompositionBatch();
batch.AddPart(calcImport);
container.Compose(batch);
```

The hosting application WPF Calculator loads two different kinds of parts. The first part implements the ICalculator interface and is loaded in the InitializeContainer method shown previously. The parts that implement the interface ICalculatorExtension are loaded in the RefreshExtensions method. Container.ComposeParts gets the import from the CalculatorExtensionImport class and connects it
