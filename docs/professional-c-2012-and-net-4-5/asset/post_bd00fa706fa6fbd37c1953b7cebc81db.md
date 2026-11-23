
type double and an Operation property that is defined by an enumeration. Depending on the value of the Operation property, different calculations are done on the x and y input properties, and a string is returned (code file MarkupExtensionDemo/CalculatorExtension.cs):

```
using System;
using System.Windows;
using System.Windows.Markup;
namespace Wrox.ProCSharp.XAML
{
    public enum Operation
    {
        Add,
        Subtract,
        Multiply,
        Divide
    }
    [MarkupExtensionReturnType(typeof(string))]
    public class CalculatorExtension : MarkupExtension
    {
        public CalculatorExtension()
        {
        }
        public double X { get; set; }
        public double Y { get; set; }
        public Operation Operation { get; set; }
        public override object ProvideValue(IServiceProvider serviceProvider)
        {
            IProvideValueTarget provideValue =
                serviceProvider.GetService(typeof(IProvideValueTarget))
                as IProvideValueTarget;
            if (provideValue == null)
            {
                var host = provideValue.TargetObject as FrameworkElement;
                var prop = provideValue.TargetProperty as DependencyProperty;
            }
            double result = 0;
            switch (Operation)
            {
                case Operation.Add:
                    result = X + Y;
                    break;
                case Operation.Subtract:
                    result = X - Y;
                    break;
                case Operation.Multiply:
                    result = X * Y;
                    break;
                case Operation.Divide:
                    result = X / Y;
                    break;
                default:
                    throw new ArgumentException("invalid operation");
            }
            return result.ToString();
        }
    }
}
```

The markup extension can now be used with an attribute syntax in the first TextBlock to add the values 3 and 4, or with the element syntax with the second TextBlock (XAML file MarkupExtensionDemo/MainWindow.xaml).

```
<Window x:Class="Wrox.ProCSharp.XAML.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:lcl="clr-namespace:Wrox.ProCSharp.XAML"
    Title="MainWindow" Height="350" Width="525">
  <StackPanel>
    <TextBlock Text="{lcl:Calculator Operations=Add, X=3, Y=4}" />
    <lcl:CalculatorExtension x:Key="calc" />
    <TextBlock Text="{StaticResource calc}">
      <lcl:CalculatorExtension>
        <lcl:CalculatorExtension.Operation>
          <lcl:Operation>Multiply</lcl:Operation>
        </lcl:CalculatorExtension.Operation>
        <lcl:CalculatorExtension.X>
          <x:Arguments>
            <x:Double>7</x:Double>
          </x:Arguments>
        </lcl:CalculatorExtension.X>
        <lcl:CalculatorExtension.Y>11</lcl:CalculatorExtension.Y>
      </lcl:CalculatorExtension>
    </TextBlock>
    <TextBlock Text="{StaticResource calc}" />
  </StackPanel>
</Window>
```

## XAML-Defined Markup Extensions

Markup extensions provide a lot of capabilities, and indeed XAML-defined markup extensions have already been used in this chapter. x:Array, which was shown in the "Collections" section, is defined as the markup extension class ArrayExtension. With this markup extension, using the attribute syntax is not possible because it would be difficult to define a list of elements.

Other markup extensions that are defined with XAML are the TypeExtension (x:Type), which returns the type based on string input; NullExtension (x:Null), which can be used to set values to null in XAML; and StaticExtension (x:Static), which is used to invoke static members of a class.

WPF, WF, and WCF define markup extensions that are specific to these technologies. WPF uses markup extensions to access resources, for data binding, and for color conversion; WF uses markup extensions with activities; and WCF defines markup extensions for endpoint definitions.

## READING AND WRITING XAML

Several APIs exist for reading and writing XAML. There are high-level APIs that are easy to use but have less functionality, and low-level APIs with more features. Technology-specific APIs that make use of specific WPF or WF features are also available. XAML can be read from a textual XML form, from BAML, or from object trees, and written to XML or object trees.

Generic high-level APIs are available in the namespace System.Xaml. The class XamlServices allows loading, parsing, saving, and transforming XAML. XamlServices.Load can load XAML code from a file, a stream, or a reader, or by using a XamlReader object. XamlReader (in the namespace System.Xaml) is an abstract base class that has several concrete implementations. XamlObjectReader reads an object tree, XamlReader reads XAML from an XML file, and Baml2006Reader reads the binary form of XAML. XamlWriter is the counterpart to XamlReader in the namespace System.Activities.Debugger, is a special reader for WF with special debugging support.

When passing XAML code in a string to XamlServices, the Parse method can be used. XamlServices.Save can be used to save XAML code. With the Save method you can use data sources similar to those used with the Load method. The object passed can be saved to a string, a stream, a TextWriter, a XamlWriter, or an XmlWriter. XamlWriter is an abstract base class. Classes that derive from XamlWriter are XamlObjectWriter and XamlXmlWriter. With the release of .NET 4.5, there's no writer for BAML code, but it is expected to have a BAML writer available at a later time.

When converting XAML from one format to another, you can use XamlServices.Transform. With the Transform method, you pass a XamlReader and a XamlWriter so that you can convert any format that is supported by specific readers and writers.

Instead of using the high-level API XamlServices class, you can use generic low-level APIs directly, which means using specific XamlReader and XamlWriter classes. With a reader, you can read node by node from a XAML tree with the Read method.

The generic XamlServices class doesn't support specific WPF features such as dependency properties or freezable objects. To read and write WPF XAML, you can use the classes XamlReader and XamlWriter from the namespace System.Windows.Markup that is defined in the assembly PresentationFramework, and thus has access to the WPF features. The names of these classes might be confusing, as the same class names are used with classes from different namespaces. System.Xaml.XamlReader is the abstract base class for readers; System.Windows.Markup.XamlReader is the WPF class to read XAML. This can be even more confusing when using the Load method of the WPF XamlReader class that accepts a System.Xaml.XamlReader as argument.

An optimized version to read XAML for WF is WorkflowXamlServices in the namespace System.Activities. This class is used to create dynamic activities during runtime.

NOTE Dynamic activities and Windows Workflow Foundation are explained in Chapter 45, “Windows Workflow Foundation.”

The following simple example loads XAML dynamically from a file to create an object tree and to attach the object tree to a container element, such as a StackPanel:

```
FileStream stream = File.OpenRead("Demo1.xml");
object tree = System.Windows.Markup.XamlReader.Load(stream);
container1.Children.Add(tree as UIElement);
```

## SUMMARY

In this chapter, you've seen the core functionality of XAML and some specific characteristics such as dependency properties, attached properties, bubbling and tunneling events, and markup extensions. With these features, you are not only seen the foundation of XAML based technologies, but also ways how C# and .NET features like properties and events can be adapted to extended use cases. Properties have been enhanced to support change notification and validation (dependency properties), and ways on adding properties to controls that don't really offer such properties (attached properties). Events have been enhanced with bubbling and tunneling functionality.

All these features facilitate the foundation for different XAML technologies, such as WPF, WF, and Windows 8 applications.

You can read more about XAML and see XAML in action in a lot of chapters in this book. In particular, you should read Chapters 35 and 36 for WPF, Chapter 37 for XPS, Chapter 38 for Windows 8 apps and Chapter 45 for Windows Workflow Foundation.

The next chapter is about the Managed Extensibility Framework (MEF).
