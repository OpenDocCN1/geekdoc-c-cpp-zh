
```
public string Result
{
    get { return result; }
    set { SetProperty(ref result, value); }
}

private string fullInputText;
public string PullInputText
{
    get { return fullInputText; }
    set { fullInputText = value; }
}
```

```
private readonly ObservableCollection<IOperation> calcAddInOperators =
    new ObservableCollection<IOperation>();
public object syncCalcAddInOperators = new object();
public ObservableCollection<IOperation> CalcAddInOperators
{
    get
    {
        return calcAddInOperators;
    }
}
private readonly ObservableCollection<Lazy<ICalculatorExtension>>
    calcExtensions = new ObservableCollection<Lazy<ICalculatorExtension>>();
public ObservableCollection<Lazy<ICalculatorExtension>> CalcExtensions
{
    get
    {
        return calcExtensions;
    }
}
private readonly ObservableCollection<Lazy<ICalculatorExtension>>
    activatedExtensions = new ObservableCollection<Lazy<ICalculatorExtension>>();
public object syncActivatedExtensions = new object();
public ObservableCollection<Lazy<ICalculatorExtension>> ActivatedExtensions
{
    get
    {
        return activatedExtensions;
    }
}
```

## Importing Collections

An import connects to an export. When using exported parts, an import is needed to make the connection. With the Import attribute, it's possible to connect to a single export. If more than one add-in should be loaded, the ImportMany attribute is required and needs to be defined as an array type or IEnumerable<T>. Because the hosting calculator application allows many calculator extensions that implement the interface ICalculatorExtension to be loaded, the class CalculatorExtensionImport defines the property CalculatorExtensions of type IEnumerable<ICalculatorExtension> to access all the calculator extension parts (code file WPF\Calculator\Calculator\CalculatorExtensionImport.cs):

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

The Import and ImportMany attributes enable the use of ContractName and ContractType to map the import to an export. Other properties that can be set with these attributes are AllowRecomposition and RequiredCreationPolicy. AllowRecomposition enables dynamic mapping to new exports while the application is running, and the unloading of exports. With RequiredCreationPolicy, you can specify whether the parts should be shared (CreationPolicy.Shared) or not shared (CreationPolicy.NonShared) between requestors, or whether the policy should be defined by the container (CreationPolicy.Any).

You can get a confirmation that all imports are successful (or errors in case they are not), you can implement the interface IPartImportsSatisfiedNotification. This interface just defines a single method, OnImportsSatisfied, which is called when all imports of the class are successful. In the CalculatorImport class, the method fires an ImportsSatisfied event (code file WPF/Calculator/Calculator/CalculatorImport.cs):

```
using System;
using System.ComponentModel.Composition;
using System.Windows.Controls;
namespace Wrox.ProCSharp.MEF
{
   public class CalculatorImport : IPartImportsSatisfiedNotification
   {
      public event EventHandler<ImportEventArgs> ImportsSatisfied;
      [Import(typeof(ICalculator))]
      public ICalculator Calculator { get; set; }
      public void OnImportsSatisfied()
      {
         if (ImportsSatisfied != null)
         ImportsSatisfied(this, new ImportEventArgs {
         StatusMessage = "Calculator Import successful" });
      }
   }
}
```

The event of the CalculatorImport is connected to an event handler on creation of the CalculatorImport to write a message to a Status property that is bound in the UI for displaying status information (code file WPF/Calculator/CalculatorManager/MainWindow.xaml.cs):

```
public sealed class CalculatorManager : IDisposable
{
   private DirectoryCatalog catalog;
   private CompositionContainer container;
   private CalculatorImport calcImport;
   private CalculatorExtensionImport calcExtensionImport;
   private CalculatorViewModel vm;
   public CalculatorManager(CalculatorViewModel vm)
   {
      this.vm = vm;
   }
   public async void InitializeContainer()
   {
       catalog = new DirectoryCatalog(Properties.Settings.Default.AddInDirectory);
       container = new CompositionContainer(catalog);

       calcImport = new CalculatorImport();
       calcImport.ImportsSatisfied += (sender, e) =>
       {
           vm.Status += string.Format("{0}\n", e.StatusMessage);
       };

       await Task.Run(() =>
       {
           container.ComposeParts(calcImport);
       });

       await InitializeOperationsAsync();
   }
}
```

## Lazy Loading of Parts

By default, parts are loaded from the container—for example, by calling the extension method ComposeParts on the CompositionContainer. With the help of the Lazy<T> class, the parts can be loaded on first access. The type Lazy<T> enables the late instantiation of any type T and defines the properties IsValueCreated and Value. IsValueCreated is a Boolean that returns the information if the contained type T is already instantiated. Value initializes the contained type T on first access and returns the instance.

The import of an add-in can be declared to be of type Lazy<T>, as shown in the Lazy<ICalculator> example (code file WPF Calculator/Calculator/CalculatorImport.cs):

```
[Import(typeof(ICalculator))]
public Lazy<ICalculator> Calculator { get; set; }
```

Calling the imported property also requires some changes to access the Value property of the Lazy<T> type. calcImport is a variable of type CalculatorImport. The Calculator property returns Lazy<ICalculator>. The Value property instantiates the imported type lazily and returns the ICalculator interface, enabling the GetOperations method to be invoked in order to get all supported operations from the calculator add-in (code file WPF Calculator/Calculator/CalculatorManager.cs):

```
public Task InitializeOperationsAsync()
{
    Contract.Requires(calcImport != null);
    Contract.Requires(calcImport.Calculator != null);
    return Task.Run(() =>
    {
        var operators = calcImport.Calculator.Value.GetOperations();
        lock (vm.syncAddInOperators)
        {
            vm.CalcAddInOperators.Clear();

            foreach (var op in operators)
            {
                vm.CalcAddInOperators.Add(op);
            }
        }
    });
}
```

## Reading Metadata with Lazily Instantiated Parts

The parts FuelEconomy and TemperatureConversion—all the parts that implement the interface ICalculatorExtension—are lazy loaded as well. As you've seen earlier, a collection can be imported with a property of IEnumerable<T>. Instantiating the parts lazily, the property can be of type IEnumerable<Lazy<T>>. Information about these parts is needed before instantiation in order to display information to the user about what can be expected with these parts. These parts offer additional information using metadata. Metadata can be defined using attributes on the exported type together with two generic type parameters. Using Lazy<ICalculatorExtension, ICalculatorExtensionMetadata>, the first generic parameter, CalculatorExtension, is used to access the members of the instantiated type; the second generic parameter, ICalculatorExtensionMetadata, is used to access metadata information (code file WPFCalculator/Calculator/CalculatorExtensionImport.cs):

```
public class CalculatorExtensionImport : IPartImportsSatisfiedNotification
{
    public event EventHandler<ImportEventArgs> ImportsSatisfied;

    [ImportMany(AllowRecomposition = true)]
    public IEnumerable<Lazy<ICalculatorExtension, ICalculatorExtensionMetadata>>
        CalculatorExtensions { get; set; }

    public void OnImportsSatisfied()
    {
        if (ImportsSatisfied != null)
        {
            ImportsSatisfied(this, new ImportEventArgs
            { StatusMessage = "ICalculatorExtension imports successful" });
        }
    }
}
```

The method RefreshExtensions imports the calculator extension parts based on their Lazy type and adds the lazy types to the collection CalcExtensions shown earlier (code file WPFCalculator/Calculator/CalculatorManager.cs):

```
public void RefreshExtensions()
{
    catalog.Refresh();
    calculatorExtensionImport = new CalculatorExtensionImport();
    calculatorExtensionImport.ImportsSatisfied += (sender, e) =>
    {
        vm.Status = String.Format("{0}\n", e.StatusMessage);
    };

    container.ComposeParts(calculatorExtensionImport);
    vm.CalculatorExtensions.Clear();
    foreach (var extension in calculatorExtensionImport.CalculatorExtensions)
    {
        vm.CalcExtensions.Add(extension);
    }
}
```

Within the XAML code, metadata information is bound. The Lazy type has a Metadata property that returns ICalculatorExtensionMetadata. This way, description, Title, and ImageUri can be accessed for data binding without instantiating the add-ins. XAML file WPFCalculator/Calculator/MainWindow.xaml):

```
<RibbonGroup Header="Addins" ItemsSource="{Binding CalcExtensions}">
    <RibbonGroup.ItemTemplate>
        <DataTemplate>
            <RibbonButton ToolTip="{Binding Metadata.Description}"
                Label="{Binding Metadata.Title}" Tag="{Binding}">
```
