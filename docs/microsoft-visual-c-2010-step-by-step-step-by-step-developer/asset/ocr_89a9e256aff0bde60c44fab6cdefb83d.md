Styles have scope. If you attempt to reference the buttonStyle style from the second button on the form, it will have no effect. One solution is to create a copy of this style and add it to the Resources element of the second button, and then reference it, like this:

```
<Grid>
    <Button Style="{DynamicResource buttonStyle}" Content="Button"
        Panel.ZIndex="1" Margin = "169,84,34,0" Name="button1" Height="23"
        VerticalAlignment="Top">
        <Button.Resources>
            <Style x:Key="buttonStyle">
                <Setter Property="Button.Background" Value="Gray"/>
                <Setter Property="Button.Foreground" Value="White"/>
                <Setter Property="Button.FontFamily" Value="Comic Sans MS"/>
            </Style>
        </Button.Resources>
    </Button>
    <Button>
        <Button.Style>
            <DynamicResource ResourceKey="buttonStyle"/>
        </Button.Style>
        <Panel.ZIndex="1" Height="23" Margin="0,0,0,0" Name="button2"
        Width="76">
        <Button.Resources>
            <Style x:Key="buttonStyle">
                <Setter Property="Button.Background" Value="Gray"/>
                <Setter Property="Button.Foreground" Value="White"/>
                <Setter Property="Button.FontFamily" Value="Comic Sans MS"/>
            </Style>
        </Button.Resources>
    </Button>
    ...
</Grid>
```

However, this approach can get very repetitive and becomes a maintenance nightmare if you need to change the style of buttons. A much better strategy is to define the style as a resource for the window, and then you can reference it from all controls in that window.

+   3. In the XAML pane, add a <Window.Resources> element above the grid, move the definition of the buttonStyle style to this new element, and then delete the <Button.Resources> element from the first button. Add or modify the Style property of both buttons to reference this style. The updated code for the entire XAML description of the form is as follows, with the resource definition and references to the resource shown in bold type:

```
<window x:Class="BellRingers.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="Midlothshire Bell Ringers Association - Members"
    Height="350" Width="525">
    <Window.Resources>
        <Style x:Key="buttonStyle">
            <Setter Property="Button.Background" Value="Gray"/>
            <Setter Property="Button.Foreground" Value="White"/>
```