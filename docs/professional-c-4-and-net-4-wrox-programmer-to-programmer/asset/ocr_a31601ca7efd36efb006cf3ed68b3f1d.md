used. The pack URI can be assigned as *absolute*, where the URI begins with `pack://`, or as *relative*, as it is used in this example. With relative syntax, the referenced assembly `ResourceLib`, which includes the dictionary, is first after the `/` followed by `component`. Component means that the dictionary is included as a resource in the assembly. After that, the name of the dictionary file `Dictionary1.xaml` is added. If the dictionary is added into a subfolder, the folder name must be declared as well:

```
```xml
<Application x:Class="StylesAndResources.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    StartupUri="Window1.xaml">
<Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <ResourceDictionary Source="/ResourceLib;component/Dictionary1.xaml" />
            <ResourceDictionary Source="/ResourceLib;component/MergeDictionaries">
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
</Application.Resources>
</Application>
```
```

code snippet StylesAndResources/App.xaml

Now it is possible to use the resources from the referenced assembly in the same way as local resources:

```
```xml
<Button Width="300" Height="50" Style="{StaticResource PinkButtonStyle}"
    Content="Referenced Resource" />
```
```

code snippet StylesAndResources/ResourceDemo.xaml

# TRIGGERS

With triggers you can change the look and feel of your controls dynamically because of some events or some property value changes. For example, when the user moves with the mouse over a button, the button can change its look. Usually, you need to do this with the C# code. With WPF, you can also do this with XAML, as long as only the UI is influenced.

There are several triggers with XAML. Property triggers are activated as soon as a property value changes. Multi-triggers are based on multiple property values. Event triggers fire when an event occurs. Data triggers happen when data that is bound is changed. In this section, property triggers, multi-triggers, and data triggers are discussed. Event triggers are explained later with animations.

# Property Triggers

The `Style` class has a `Triggers` property where you can assign property triggers. The following example includes a `Button` element inside a `Grid` panel. With the `Window` resources, a default style for `Button` elements is defined. This style specifies that the background is set to `LightBlue` and the `FontSize` to 17. This is the style of the button elements when the application is started. Using triggers, the style of the controls change. The triggers are defined within the `Style.Trigger` element, using the `Trigger` element. One trigger is assigned to the property `IsMouseOver`, the other trigger is assigned to the property `IsPressed`. Both of these properties are defined on the `Button` class that the style applies to. If `IsMouseOver` has a value of `true`, then the trigger fires and sets the `Foreground` property to `Red` and the `FontSize` property to 22. If the `Button` is pressed, then the property `IsPressed` is true, and the second trigger fires and sets the `Foreground` property of the `TextBox` to `Yellow`.

> If the `IsPressed` property is set to true, the `IsMouseOver` property will be true as well. Pressing the button also requires that the mouse is over the button. Pressing the button triggers it to fire and changes the properties accordingly. Here the order of triggers is important. If the `IsPressed` property is moved before the `IsMouseOver` property trigger, the `IsMouseOver` property trigger overrides the values that the first trigger set.