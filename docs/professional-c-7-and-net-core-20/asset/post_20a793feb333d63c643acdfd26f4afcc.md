
## Setting Properties as Attributes

With the previous XAML samples, properties of classes have been set by using XML attributes. To set properties from XAML, you can use XML attributes as long as the property type can be represented as a string or there is a conversion from a string to the property type. The following code snippet sets the Content and Background properties of the Button element with XML attributes:

```
<Button Content="Click Me!" Background="LightGoldenrodYellow" />
```

With the previous code snippet, the Content property is of type object and thus accepts a string. The Background property is of type Brush. A string is converted to a SolidColorBrush type that derives from Brush.

## Using Properties as Elements

It's also always possible to use the element syntax to supply the value for properties. You can set the Background property of the Button class with the child element Button.Background. The following code snippet defines the Button with the same result as shown earlier with attributes:

```
<Button Click="OnButtonClick">
    Click Me!
    <Button.Background>
        <SolidColorBrush Color="LightGoldenrodYellow" />
    </Button.Background>
</Button>
```

Using elements instead of attributes allows you to apply more complex brushes to the Background property, such as a LinearGradientBrush, as shown in the following example (code file XAMLIntro/MainWindow.xaml):

```
<Button x:Name="button1" Click="OnButtonClick">
    Click Me!
    <Button.Background>
        <LinearGradientBrush StartPoint="0.5,0.0" EndPoint="0.5, 1.0">
            <GradientStop Offset="0.0" Color="Yellow" />
            <GradientStop Offset="0.3" Color="Orange" />
            <GradientStop Offset="0.7" Color="Red" />
            <GradientStop Offset="1.1" Color="DarkRed" />
        </LinearGradientBrush>
    </Button.Background>
</Button>
```

NOTE When setting the content in the sample, neither the Content attribute nor a Button.Content element is used to write the content; instead, the content is written directly as a child value to the Button element. That's possible because with a base class of the button class (ContentControl), the ContentProperty attribute is applied with [ContentProperty("Content")]. This attribute marks the Content property as a ContentProperty. This way the direct child of the XAML element is applied to the Content property.

## Dependency Properties

XAML uses dependency properties for data binding, animations, property change notification, styling, and so forth. What's the reason for dependency properties? Let's assume you create a class with 100 properties of type int, and this class is instantiated 100 times on a single form. How much memory is needed? Because an int has a size of 4 bytes, the result is 4 x 100 x 100 = 40,000 bytes. Did you already have a look at the properties of an XAML element? Because of the huge inheritance hierarchy, a XAML element defines hundreds of properties. The property types are not simple int types, but a lot more complex types instead. I think you can imagine that such properties could consume a huge amount of memory. However, usually you change only the values of a few of these properties, and most of the properties keep their default values that are common for all instances. This dilemma is solved with dependency properties. With dependency properties, an object memory is not allocated for every property and every instance. Instead, the dependency property system manages a dictionary of all properties and allocates memory only if a value is changed. Otherwise, the default value is shared between all instances.

Dependency properties also have built-in support for change notification. With normal properties, you need to implement the interface INotifyPropertyChanged for change notification. How the interface INotifyPropertyChanged can be implemented is explained later in this chapter in the section "Data Binding." Such a change mechanism is built-in with dependency properties. For data binding, the property of the UI element that is bound to the source of a .NET property must be a dependency property. Now, let’s get into the details of dependency properties.

From the outside, a dependency property looks like a normal .NET property. However, with a normal .NET property you usually also define the data member that is accessed by the get and set accessors of the property:

```
private int _value;
public int Value
{
    get => _value;
    set => _value = value;
}
```

That's not the case with dependency properties. A dependency property usually has a get and set accessor of a property as well. This is common with normal properties. However, with the implementation of the get and set accessors, the methods GetValue and SetValue are invoked. GetValue and SetValue are members of the base class DependencyObject, which also stipulates a requirement for dependency objects—that they must be implemented in a class that derives from DependencyObject.

With a dependency property, the data member is kept inside an internal collection that is managed by the base class and only allocates data if the value changes. With unchanged values the data can be shared between different instances or base classes. The GetValue and SetValue methods require a DependencyProperty argument. This argument is defined by a static member of the class that has the same name as the property appended to the term Property. With the property Value, the static member has the name ValueProperty. DependencyProperty.Register is a helper method that registers the property in the dependency property system. The following code snippet uses the Register method with four arguments to define the name of the property, the type of the property, the type of the owner—that is the class MyDependencyObject—and the default value with the help of PropertyMetadata (code file DependencyObjectSample/MyDependencyObject.cs):

```
public class MyDependencyObject : DependencyObject
{
    public int Value
    {
        get => (int)GetValue(ValueProperty);
        set => SetValue(ValueProperty, value);
    }

    public static readonly DependencyProperty ValueProperty =
        DependencyProperty.Register("Value", typeof(int),
        typeof(MyDependencyObject), new PropertyMetadata(0));
}
```

## Creating a Dependency Property

This section looks at an example that defines not one but three dependency properties. The class MyDependencyObject defines the dependency properties Value, Minimum, and Maximum. All of these properties are dependency properties that are registered with the method DependencyProperty.Register. The methods GetValue and SetValue are members of the base class DependencyObject. For the Minimum and Maximum properties, default values are defined that can be set with the DependencyProperty.RegisterMetadata method. The Minimum property is set to 0, and the Maximum property is set to 100 (code file DependencyObjectSample/MyDependencyObject.cs):

```
public class MyDependencyObject : DependencyObject
{
    public int Value
    {
        get => (int)GetValue(ValueProperty);
        set => SetValue(ValueProperty, value);
    }

    public static readonly DependencyProperty ValueProperty =
        DependencyProperty.Register(nameof(Value), typeof(int),
        typeof(MyDependencyObject));

    public int Minimum
    {
        get => (int)GetValue(MinimumProperty);
        set => SetValue(MinimumProperty, value);
    }

    public static readonly DependencyProperty MinimumProperty =
        DependencyProperty.Register(nameof(Minimum), typeof(int),
        typeof(MyDependencyObject), new PropertyMetadata(0));

    public int Maximum
    {
        get => (int)GetValue(MaximumProperty);
        set => SetValue(MaximumProperty, value);
    }

    public static readonly DependencyProperty MaximumProperty =
        DependencyProperty.Register(nameof(Maximum), typeof(int),
        typeof(MyDependencyObject), new PropertyMetadata(100));
}
```

> NOTE Within the implementation of the get and set property accessors, you should not do anything other than invoke the GetValue and SetValue methods. Using the dependency properties, the property values can be accessed from the outside with the GetValue and SetValue methods, which is also done from UWP; therefore, the strongly typed property accessors might not be invoked at all. They are just here for convenience, so you can use the normal property syntax from your custom code.

## Value Changed Callbacks and Events

To get some information on value changes, dependency properties also support value changed callbacks. You can add a DependencyPropertyChanged event handler to the DependencyProperty.Register method that is invoked when the property value changes. In the sample code, the handler method OnValueChanged is assigned to the PropertyChangedCallback of the PropertyMetadata
