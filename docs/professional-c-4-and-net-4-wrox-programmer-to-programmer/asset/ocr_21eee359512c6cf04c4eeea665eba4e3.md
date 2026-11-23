```
<Window x:Class="TriggerDemo.PropertyTriggerWindow*"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="PropertyTriggers" Height="300" Width="300">
<Window.Resources>
    <Style TargetType="Button">
        <Setter Property="Background" Value="LightSlate" />
        <Setter Property="FontSize" Value="17" />
        <Style.Triggers>
            <Trigger Property="IsMouseOver" Value="True">
                <Setter Property="Foreground" Value="Red" />
                <Setter Property="FontSize" Value="22" />
            </Trigger>
            <Trigger Property="IsPressed" Value="True">
                <Setter Property="Foreground" Value="Yellow" />
            </Trigger>
            <Trigger Property="IsPressed" Value="False">
                <Setter Property="FontSize" Value="22" />
            </Trigger>
        </Style.Triggers>
    </Style>
</Window.Resources>
<Grid>
    <Button Width="200" Height="30" Content="Click me!" />
</Grid>
</Window>
```

code snippet TriggerDemo/PropertyTriggerWindow.xaml

You don't need to reset the property values to the original values when the reason for the trigger is not valid anymore. For example, you don't need to define a trigger for IsMouseOver=true and IsMouseOver=false. As soon as the reason for the trigger is no longer valid, the changes made by the trigger action are reset to the original values automatically.

![](bbox=[0.55, 0.48, 0.9, 0.55])

Figure 35-20 shows the trigger sample application, where on mouse focus the foreground and font size of the button are changed from their original values.

> When using property triggers, it is extremely easy to change the look of controls, fonts, colors, opacity, and the like. When the mouse moves over them, the keyboard sets the focus — not a single line of programming code is required.

The Trigger class defines the following properties to specify the trigger action.

| TRIGGER PROPERTY | DESCRIPTION |
| :--- | :--- |
| Property | With property triggers, the Property and Value properties are used to specify when the trigger should fire, for example, Property="IsMouseOver" Value="True". |
| Value | |
| Setters | As soon as the trigger fires, you can use Setters to define a collection of Setter elements to change values for properties. The Setter class defines the properties Property, TargetName, and Value for the object properties to change. |
| EnterActions | Instead of defining setters, you can define EnterActions and ExitActions. With both of these properties, you can define a collection of TriggerAction elements. EnterActions fires when the trigger starts (with a property trigger, when the Property/Value combination applies); ExitActions fires before it ends (just at the moment when the Property/Value combination no longer applies). Trigger actions that you can specify with these actions are derived from the base class TriggerAction, such as, SoundPlayerAction and BeginStoryboard. With SoundPlayerAction, you can start the playing of sound. BeginStoryboard is used with animation, which will be shown later in this chapter. |
| ExitActions | |