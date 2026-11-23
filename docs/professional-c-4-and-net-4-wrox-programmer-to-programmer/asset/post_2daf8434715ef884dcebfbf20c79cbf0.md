
```csharp
private int val;
public int Value
{
    get
    {
        return val;
    }
    set
    {
        val = value;
    }
}
```

That's not the case with dependency properties. A dependency property usually has a get and set accessor of a property as well. With the implementation of the get and set accessors, the methods GetValue() and SetValue() are invoked. GetValue() and SetValue() are members of the base class DependencyObject, which also gives you a requirement for dependency objects — that they must be implemented in a class that derives from DependencyObject.

With a dependency property, the data member is kept inside an internal collection that is managed by the base class and only allocates data if the value is changed. With unchanged values, the data can be shared between different instances or also base classes. The GetValue and SetValue methods require a DependencyProperty argument. This argument is defined by a static member of the class that has the same name as the property appended to the term Property. With the property Value, the static member has the name ValueProperty. DependencyProperty.Register() is a helper method that registers the property with the property system. In this code snippet the register method is used with three arguments to define the name of the property, the type of the property, and the type of the owner that is the class MyDependencyObject.

```csharp
public int Value
{
    get { return (int)GetValue(ValueProperty); }
    set { SetValue(ValueProperty, value); }
}
public static readonly DependencyProperty ValueProperty =
    DependencyProperty.Register("Value", typeof(int), typeof(MyDependencyObject));
```

code snippet DependencyObjectDemo/MyDependencyObject.cs

## Creating a Dependency Property

Let's look at a sample that defines not one but three dependency properties. The class MyDependencyObject defines the dependency properties Value, Minimum, and Maximum. All of these properties are dependency properties that are registered with the method DependencyProperty.Register(). The methods GetValue() and SetValue() are members of the base class DependencyObject. For the Minimum and Maximum properties, default values are defined that can be set with the DependencyProperty.Register() method and a fourth method to set the PropertyMetadata. Using a constructor with one parameter, PropertyMetadata, the Minimum property is set to 0, and the Maximum property is set to 100.

```csharp
using System;
using System.Windows;
namespace Wrox.ProCSharp.XAML
{
    class MyDependencyObject : DependencyObject
    {
        public int Value
        {
            get { return (int)GetValue(ValueProperty); }
            set { SetValue(ValueProperty, value); }
        }

        public static readonly DependencyProperty ValueProperty =
            DependencyProperty.Register("Value", typeof(int), typeof(MyDependencyObject));

        public int Minimum
        {
            get { return (int)GetValue(MinimumProperty); }
            set { SetValue(MinimumProperty, value); }
        }

        public static readonly DependencyProperty MinimumProperty =
            DependencyProperty.Register("Minimum", typeof(int), typeof(MyDependencyObject),
            new PropertyMetadata(0));

        public int Maximum
        {
            get { return (int)GetValue(MaximumProperty); }
            set { SetValue(MaximumProperty, value); }
        }

        public static readonly DependencyProperty MaximumProperty =
            DependencyProperty.Register("Maximum", typeof(int), typeof(MyDependencyObject),
            new PropertyMetadata(100));
    }
}
```

code snippet DependencyObjectDemo/MyDependencyObject.cs

> Within the get and set property accessors you may not do more than just calling the GetValue() and SetValue() methods. Using the dependency properties, the property values can be accessed from the outside with the GetValue() and SetValue() methods, which is also done from WPF, and thus, the strongly-typed property accessors might not be invoked at all. They are just here for convenience for custom code.

## Coerce Value Callback

Dependency properties support coercion. With coercion, the value of the property can be checked to see if it is valid, for example, that it falls within a valid range. That's why the Minimum and Maximum properties are included in the sample. Now the registration of the Value property is changed to pass the event handler method CoerceValue() to the constructor of PropertyMetadata, which is passed as an argument to the DependencyProperty.Register() method. The CoerceValue() method is now invoked with every change of the property value from the implementation of the SetValue() method. Within CoerceValue(), the set value is checked to see if it falls within the range between the minimum and maximum, and the value is set accordingly if this is not the case.

```csharp
using System;
using System.Windows;

namespace Wrox.ProCSharp.XAML
{
    class MyDependencyObject : DependencyObject
    {
        public int Value
        {
            get { return (int)GetValue(ValueProperty); }
            set { SetValue(ValueProperty, value); }
        }

        public static readonly DependencyProperty ValueProperty = DependencyProperty.Register("Value", typeof(int), typeof(MyDependencyObject), new PropertyMetadata(0, null, CoerceValue));

        public int Minimum
        {
            get { return (int)GetValue(MinimumProperty); }
            set { SetValue(MinimumProperty, value); }
        }

        public static readonly DependencyProperty MinimumProperty = DependencyProperty.Register("Minimum", typeof(int), typeof(MyDependencyObject), new PropertyMetadata(0));

        public int Maximum
        {
            get { return (int)GetValue(MaximumProperty); }
            set { SetValue(MaximumProperty, value); }
        }

        public static readonly DependencyProperty MaximumProperty = DependencyProperty.Register("Maximum", typeof(int), typeof(MyDependencyObject), new PropertyMetadata(100));

        private static object CoerceValue(DependencyObject element, object value)
        {
            int newValue = (int)value;
            MyDependencyObject myDependencyObject = (MyDependencyObject)element;
            newValue = Math.Max(control.Minimum, Math.Min(control.Maximum, newValue));
            return newValue;
        }
    }
}
```

code snippet DependencyObjectDemo/MyDependencyObject.cs

## Value Changed Callbacks and Events

To get some information on value changes, dependency properties also support value change callbacks. You can add a DependencyPropertyChanged event handler to the DependencyProperty.Register() method that is invoked when the property value changes. In the sample code, the handler method OnValueChanged() is assigned to the PropertyChangedCallback to the PropertyMetadata object. In the OnValueChanged method, you can access the old and new values of the property with the DependencyPropertyChangedEventArgs e argument.

```csharp
using System;
using System.Windows;
namespace Wrox.ProCSharp.XAML
{
    class MyDependencyObject : DependencyObject
    {
        public int Value
        {
            get { return (int)GetValue(ValueProperty); }
            set { SetValue(ValueProperty, value); }
        }

        public static readonly DependencyProperty ValueProperty =
            DependencyProperty.Register("Value", typeof(int), typeof(MyDependencyObject),
                new PropertyMetadata(0, OnValueChanged));

        //...

        private static void OnValueChanged(DependencyObject obj,
            DependencyPropertyChangedEventArgs args)
        {
            int oldValue = (int)args.OldValue;
            int newValue = (int)args.NewValue;
            //...
        }
    }
}
```

code snippet DependencyObjectDemo/MyDependencyObject.cs

## BUBBLING AND TUNNELING EVENTS

Elements can be contained in elements. With XAML and WPF, you can define that a Button contains a ListBox; the ListBox contains items that are Button controls again. When you click on an inner control, the event should go all the way to the outside. WPF supports bubbling and tunneling events. Often these events are used in pairs. The PreviewMouseMove event is a tunneling event that tunnels from the outside to the inside. MouseMove follows the PreviewMouseMove event and is a bubbling event that bubbles from the inside to the outside.

> Core information about .NET events is explained in Chapter 8, “Delegates, Lambdas, and Events.”

To demonstrate bubbling, the following XAML code contains four Button controls where the surrounding StackPanel defines an event handler for the Button.Click event named OnOuterButtonClick(). Button2 contains a ListBox that has two Button controls as its children and the Click event handler OnButton2(). Both of the inner buttons also have an event handler associated with the click event.

```xml
<Window x:Class="Wrox.ProCSharp.XAML.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="MainWindow" Height="350" Width="525">
    <StackPanel Margin="10">
        <Button x:Name="button1" Content="Button 1" Margin="5" />
        <Button x:Name="Button2" Margin="5" Click="OnOuterButtonClick">
            <ListBox x:Name="listBox1">
                <Button x:Name="button1" Margin="5" Click="OnButton2">
                    Contents: Inner Button 1
                </Button>
                <Button x:Name="button2" Content="Inner Button 2" Margin="4"
                    Padding="4" Click="OnInner2" />
            </ListBox>
        </Button>
        <ListBox ItemsSource="{Binding}" />
    </StackPanel>
</Window>
```

code snippet BubbleDemo/MainWindow.xaml
