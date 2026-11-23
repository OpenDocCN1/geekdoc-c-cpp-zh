Attached properties are defined very similarly to dependency properties, as shown in the next example. The class that defines the attached properties must derive from the base class DependencyObject and defines a normal property, where the get and set accessors invoke the methods GetValue and SetValue of the base class. This is where the similarities end. Instead of invoking the method Register with the DependencyProperty class, now RegisterAttached is invoked, which registers an attached property that is available with every element (code file AttachedProperty/MyAttachedProperty.cs):

```
public class MyAttachedPropertyProvider : DependencyObject
{
    public static readonly DependencyProperty MySampleProperty =
        DependencyProperty.RegisterAttached(
            "MySample",
            typeof(string),
            typeof(MyAttachedPropertyProvider),
            new PropertyMetadata(string.Empty));

    public static void SetMySample(UIElement element, string value) =>
        element.SetValue(MySampleProperty, value);

    public static string GetMySample(UIElement element) =>
        (string)element.GetValue(MySampleProperty);
}
```

> NOTE You might assume that Grid.Row can be added only to elements within a Grid. That's not the case. Attached properties can be added to any element. However, no one would use this property value. The Grid is aware of this property and reads it from its children elements to arrange them. It doesn't read it from children of children.

In the XAML code, the attached property can now be attached to any elements. The second Button control, named button2, has the property MyAttachedPropertyProvider.MySample attached to it and the value 42 assigned (code file AttachedProperty/MainPage.xaml):

```
<Grid x:Name="grid1">
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto" />
        <RowDefinition Height="Auto" />
        <RowDefinition Height="*" />
    </Grid.RowDefinitions>
    <Button Grid.Row="0" x:Name="button1" Content="Button 1" />
    <Button Grid.Row="1" x:Name="button2" Content="Button 2"
        local:MyAttachedPropertyProvider.MySample="42" />
    <ListBox Grid.Row="2" x:Name="list1" />
</Grid>
```

Doing the same in code-behind it is necessary to invoke the static method setMyProperty of the class MyAttachedPropertyProvider. It's not possible to extend the class Button with a property. The method SetProperty gets a UIElement instance that should be extended by the property and the value. In the following code snippet, the property is attached to button1 and the value is set to sample value (code file AttachedProperty/MainPage.xaml.cs):

```
public MainPage()
{
    InitializeComponent();
    MyAttachedPropertyProvider.SetMySample(button1, "sample value");
}
//...
```