
## ATTACHED PROPERTIES

Whereas dependency properties are properties available with a specific type, with an attached property you can define properties for other types. Some container controls define attached properties for their children; for example, if the DockPanel control is used, a Dock property is available for its children. The Grid control defines Row and Column properties.

The following code snippet demonstrates how this looks in XAML. The Button class doesn't have the property Dock, but it's attached from the DockPanel:

```xml
<DockPanel>
    <Button Content="Top" DockPanel.Dock="Top" Background="Yellow" />
    <Button Content="Left" DockPanel.Dock="Left" Background="Blue" />
</DockPanel>
```

Attached properties are defined very similarly to dependency properties, as shown in the next example. The class that defines the attached properties must derive from the base class DependencyObject and defines a normal property, where the get and set accessors invoke the methods GetValue and SetValue of the base class. This is where the similarities end. Instead of invoking the method Register with the DependencyProperty property, now RegisterAttached is invoked, which registers an attached property that is now available with every element (code file AttachedPropertyTypeDemo/MyAttachedPropertyProvider.cs):

```csharp
using System.Windows;
namespace Wrox.ProCSharp.XAML
{
   class MyAttachedPropertyProvider : DependencyObject
   {
      public int MyProperty
      {
         get { return (int)GetValue(MyPropertyProperty); }
         set { SetValue(MyPropertyProperty, value); }
      }
      public static readonly DependencyProperty MyPropertyProperty =
         DependencyProperty.RegisterAttached("MyProperty", typeof(int),
         typeof(MyAttachedPropertyProvider));
      public static void SetMyProperty(UIElement element, int value)
      {
         element.SetValue(MyPropertyProperty, value);
      }
      public static int GetMyProperty(UIElement element)
      {
         return (int)element.GetValue(MyPropertyProperty);
      }
   }
}
```

> **NOTE** You might assume that DockPanel.Dock can only be added to elements within a DockPanel. In reality, attached properties can be added to any element. However, no one would use this property value. The DockPanel is aware of this property and reads it from its children elements to arrange them.

In the XAML code, the attached property can now be attached to any elements. The second Button control, named button2, has the property MyAttachedPropertyProvider.MyProperty attached to it and the value 5 assigned (XAML file AttachedPropertyDemo/MainWindow.xaml):

```xml
<Window x:Class="Wrox.ProCSharp.XAML.MainWindow"
   xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
   xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
   xmlns:local="clr-namespace:Wrox.ProCSharp.XAML"
   Height="350" Width="525">
<Grid x:Name="grid1">
<Grid.RowDefinitions>
<RowDefinition Height="Auto" />
<RowDefinition Height="Auto" />
<RowDefinition Height="*" />
</Grid.RowDefinitions>
<Button Grid.Row="0" x:Name="button1" Content="Button 1" />
<Button Grid.Row="1" x:Name="button2" Content="Button 2" local:MyAttachedPropertyProvider.MyProperty="5" />
<ListBox Grid.Row="2" x:Name="list1" />
</Grid>
</Window>
```

Doing the same in code-behind it is necessary to invoke the static method SetMyProperty of the class MyAttachedPropertyProvider. It's not possible to extend the class Button with a property. The method SetProperty needs a UIElement instance that should be extended by the property and the value. In the following code snippet, the property is attached to button1 and the value is set to 44.

The foreach loop that follows the property setting retrieves the values from the attached properties from all child elements of the element grid. The values are retrieved with the GetProperty method of the class MyAttachedPropertyProvider. This is done from the DockPanel and the grid control to retrieve the settings from its children in order to arrange them (code file AttachedPropertyDemo/MainWindow.xaml.cs):

```csharp
using System;
using System.Windows;
namespace Wrox.ProCSharp.XAML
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
               MyAttachedPropertyProvider.GetProperty(e)));
            }
         }
      }
   }
}
```

> NOTE Some mechanisms are available to extend classes later. Extension methods can be used to extend any class with methods. Extension methods only support extending classes with methods, not properties. They are explained in Chapter 3, “Objects and Types.” The ExpandoObject class allows the extension of types with methods and properties. To use this feature, the class must derive from ExpandoObject - ExpandoObject; dynamic types are explained in Chapter 12, “Dynamic Language Extensions.”

> NOTE Chapters 35, “Core WPF,” and 36, “Business Applications with WPF,” show many different attached properties in action—for example, attached properties from container controls such as Canvas, DockPanel, Grid, but also the ErrorTemplate property from the Validation class.

## MARKUP EXTENSIONS

With markup extensions you can extend XAML, with either element or attribute syntax. If an XML attribute contains curly brackets, that’s a sign of a markup extension. Often markup extensions with attributes are used as shorthand notation instead of using elements.

One example of such a markup extension is StaticResourceExtension, which finds resources. Here’s a resource of a linear gradient brush with the key gradientBrush1 (XAML file MarkupExtensionDemo/MainWindow.xaml):

```xml
<Window.Resources>
    <LinearGradientBrush x:Key="gradientBrush1" StartPoint="0.5, 0.0" EndPoint="0.5, 1.0">
        <GradientStop Offset="0" Color="Yellow" />
        <GradientStop Offset="0.3" Color="Orange" />
        <GradientStop Offset="0.7" Color="Red" />
        <GradientStop Offset="1" Color="DarkRed" />
    </LinearGradientBrush>
</Window.Resources>
```

This resource can be referenced by using the StaticResourceExtension with attribute syntax to set the Background of a TextBlock. Attribute syntax is defined by curly brackets and the name of the extension class without the Extension suffix:

```xml
<TextBlock Text="Test" Background="{StaticResource gradientBrush1}" />
```

The longer form of the attribute shorthand notation uses element syntax, as the next code snippet demonstrates. StaticResourceExtension is defined as a child element of the TextBlock.Background element. The property ResourceKey is set with an attribute to gradientBrush1. In the previous example, the resource key is not set with the property ResourceKey (which would be possible as well) but with a constructor overload where the resource key can be set:

```xml
<TextBlock Text="Test">
    <TextBlock.Background>
        <StaticResourceExtension ResourceKey="gradientBrush1" />
    </TextBlock.Background>
</TextBlock>
```

### Creating Custom Markup Extensions

A markup extension is created by defining a class that derives from the base class MarkupExtension. Most markup extensions have the Extension suffix (this naming convention is similar to the Attribute suffix with attributes, which you can read about in Chapter 15, “Reflection”). With a custom markup extension, you only need to override the method ProvideValue, which returns the value from the extension. The type that is required is annotated to the class with the attribute MarkupExtensionReturnType. With the method ProvideValue, an IServiceProvider object is passed. With this interface you can query for different services, such as IProvideValueTarget or IXamlTypeResolver. IProvideValueTarget can be used to access the control and property to which the markup extension is applied with the TargetObject and TargetProperty properties. IXamlTypeResolver can be used to resolve XAML element names to CLR objects. The custom markup extension class CalculatorExtension defines the properties x and y of
