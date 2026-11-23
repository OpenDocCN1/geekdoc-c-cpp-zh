
```csharp
{
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();

            MyAttachedPropertyProvider.SetMyProperty(button1, 44);

            foreach (object item in LogicalTreeHelper.GetChildren(grid1))
            {
                FrameworkElement e = item as FrameworkElement;
                if (e != null)
                {
                    list1.Items.Add(String.Format("{0}: {1}", e.Name,
                        MyAttachedPropertyProvider.GetMyProperty(e)));
                }
            }
        }
    }
}
```

> There are some mechanisms available to extend classes at a time. Extension methods can be used to extend any class with methods. Extension methods only support extending classes with methods, not properties. Extension methods are explained in Chapter 3, “Objects and Types.” The ExpandoObject class allows the extension of types with methods and properties. To use this feature, the class must derive from ExpandoObject. ExpandoObject and dynamic types are explained in Chapter 12, “Dynamic Language Extensions.”

> Chapters 35 and 36 show many different attached properties in action, for example attached properties from container controls such as Canvas, DockPanel, Grid, but also the ErrorTemplate property from the Validation class.

## MARKUP EXTENSIONS

With markup extensions you can extend XAML, with either element or attribute syntax. If an XML attribute contains curly brackets, that’s a sign of a markup extension. Often markup extensions with attributes are used as shorthand notation instead of using elements.

One example of such a markup extension is StaticResourceExtension, which finds resources. Here’s a resource of a linear gradient brush with the key gradientBrush1:

```xml
<Window.Resources>
    <LinearGradientBrush x:Key="gradientBrush1" StartPoint="0.5,0.0" EndPoint="0.5, 1.0">
        <GradientStop Offset="0" Color="Yellow" />
        <GradientStop Offset="0.3" Color="Orange" />
        <GradientStop Offset="0.7" Color="Red" />
        <GradientStop Offset="1" Color="DarkRed" />
    </LinearGradientBrush>
</Window.Resources>
```

This resource can be referenced by using the StaticResourceExtension with attribute syntax to set the Background property of a TextBlock. Attribute syntax is defined by curly brackets and the name of the extension class without the Extension postfix.

```xml
<TextBlock Text="Test" Background="{StaticResource gradientBrush1}" />
```

The longer form of the attribute shorthand notation uses element syntax, as the next code snippet demonstrates. StaticResourceExtension is defined as a child element of the TextBlock.Background element. The PropertyKey is set with an attribute to gradientBrush1. In the previous example, the resource key is not set with the property ResourceKey (which would be possible as well) but with a constructor overload where the resource key can be set.

```xml
<TextBlock Text="Test">
  <TextBlock.Background>
    <StaticResourceExtension ResourceKey="gradientBrush1" />
  </TextBlock.Background>
</TextBlock>
```

## Creating Custom Markup Extensions

A markup extension is created by defining a class that derives from the base class MarkupExtension. Most markup extensions have the Extension postfix (this naming convention is similar to the Attribute postfix with attributes, which you can read about in Chapter 14, “Reflection”). With a custom markup extension, you only need to override the method ProvideValue(), which returns the value from the extension. The type that is returned is annotated to the class with the attribute MarkupExtensionReturnType. With the method ProvideValue, a ServiceProvider object is passed to this method. You can query the service provider for services such as IXamlTypeResolver and IXamlNameResolver. IXamlTypeResolver can be used to access the control and property where the markup extension is applied. With the TargetObject and TargetProperty properties, IXamlTypeResolver can be used to resolve XAML element names to CLR objects. The custom markup extension class CalculatorExtension defines the properties x and y of type double and an operation property that is defined by an enumeration. Depending on the value of the Operation property, different calculations are done on the x and y input properties, and a string is returned.

```csharp
using System;
using System.Windows;
using System.Windows.Markup;

namespace Wrox.ProSharp.XAML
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
              serviceProvider.GetService(typeof(IProvideValueTarget)) as
              IProvideValueTarget;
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

The markup extension can now be used with an attribute syntax in the first TextBlock to add the values 3 and 4, or with the element syntax with the second TextBlock.

```xml
<Window x:Class="Wrox.ProCSharp.XAML.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:l="clr-namespace:Wrox.ProCSharp.XAML"
    Title="MainWindow" Height="350" Width="525">
  <StackPanel>
    <TextBlock Text="{local:Calculator Operation=Add, X=3, Y=4}" />
    <TextBlock>
      <TextBlock.Text>
        <local:CalculatorExtension>
          <local:CalculatorExtension.Operation>
            <local:Operation>Multiply</local:Operation>
          </local:CalculatorExtension.Operation>
          <local:CalculatorExtension.X>7</local:CalculatorExtension.X>
          <local:CalculatorExtension.Y>11</local:CalculatorExtension.Y>
        </local:CalculatorExtension>
      </TextBlock.Text>
    </TextBlock>
  </StackPanel>
</Window>
```

## XAML-Defined Markup Extensions

Markup extensions provide a lot of capabilities. And indeed XAML-defined markup extensions have already been used in this chapter: x:Array, which was shown in the “Collections” section, is defined as the markup extension class ArrayExtension. With this markup extension, using the attribute syntax is not possible because it would be difficult to define a list of elements.

Other markup extensions that are defined by XAML are the TypeExtension (x:Type), which returns the type based on string input; NullExtension (x:Null), which can be used to set values to null in XAML; and StaticExtension (x:Static) to invoke static members of a class.

WPF, WF, and WCF define markup extensions that are specific to these technologies. WPF uses markup extensions to access resources, for data binding, and color conversion; WF uses markup extensions with activities; and WCF defines markup extensions for endpoint definitions.

## READING AND WRITING XAML

Several APIs exist for reading and writing XAML. There are high-level APIs that are easy to use but have less functionality and low-level APIs with more features. Technology-specific APIs that make use of specific WPF or WF features are also available. XAML can be read from a textual XAML form, from BAML, or from object trees, and written to XML or object trees.

Generic high-level APIs are available in the namespace System.Xml. The class XamlServices allows loading, parsing, saving, and transforming XAML. XamlServices.Load() can load XAML code from a file, a stream, or a reader, or by using a XamlReader object. XamlReader (in the namespace System.Xml) is an abstract base class that has several concrete implementations. XamlObjectReader reads an object tree, XamlXmlReader reads XAML from an XML file, Baml2006Reader reads a binary form of XAML. XamlDebuggerXamlReader from the namespace System.Activities.Debugger is a special reader for WF with special debugging support.

When passing XAML code in a string to XamlServices, the Parse() method can be used. XamlServices.Save() can be used to save XAML code. With the Save() method you can use similar data sources as with the Load() method. The object passed can be saved to a string, a stream, a TextWriter, a XmlWriter, or an XamlWriter. XamlWriter is an abstract base class. Classes that derive from XamlWriter are XamlObjectWriter and XamlXmlWriter. In the release of .NET 4, there’s no writer for BAML code, but it is expected to have a BAML writer available at a later time.

When converting XAML from one format to another, you can use XamlServices.Transform(). With the Transform method, you pass a XamlReader and a XamlWriter so that you can convert any format that is supported by specific readers and writers.

Instead of using the high-level API XamlServices class, you can use generic low-level APIs directly, which means using specific XamlReader and XamlWriter classes. With a reader, you can read node by node from a XAML tree with the Read() method.

The generic XamlServices class doesn’t support specific WPF features such as dependency properties or freezeable objects. To read and write WPF XAML, you can use the classes XamlReader and XamlWriter from the namespace System.Windows.Markup that is defined in the assembly PresentationFramework and thus has access to the WPF features. The names of these classes might be confusing, as the same class names are used with classes from different namespaces. System.Xaml.XamlReader is the abstract base class for readers; System.Windows.Markup.XamlReader is the WPF class to read XAML. This can be even more confusing when using the Load method of the WPF XamlReader class that accepts a System.Xml.XmlReader as argument.

An optimized version to read XAML for WF is WorkflowXamlServices in the namespace System.Activities. This class is used to create dynamic activities during runtime.
