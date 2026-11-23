
```xml
<Window x:Class="TriggerDemo.DataTriggerWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="DataTrigger Window" Height="300" Width="300">
    <Window.Resources>
        <Style TargetType="ListBoxItem">
            <Setter Property="Binding" Value="Wrox Press" />
            <DataTrigger Binding="{Binding Path=Publisher}" Value="Wrox Press">
                <Setter Property="Background" Value="Red" />
            </DataTrigger>
            <DataTrigger Binding="{Binding Path=Publisher}" Value="Dummies">
                <Setter Property="Background" Value="Yellow" />
            </DataTrigger>
            <DataTrigger Binding="{Binding Path=Publisher}" Value="SybeX">
                <Setter Property="Background" Value="LightBlue" />
            </DataTrigger>
        </Style>
    </Window.Resources>
    <Grid>
        <ListBox x:Name="list1" />
    </Grid>
</Window>
```

code snippet TriggerDemo/DataTriggerWindow.xaml

```csharp
public DataTriggerWindow()
{
    InitializeComponent();
    list1.Items.Add(new Book
    {
        Title = "Professional C# 4.0",
        Publisher = "Wrox Press"
    });
    list1.Items.Add(new Book
    {
        Title = "C# 2008 for Dummies",
        Publisher = "Dummies"
    });
    list1.Items.Add(new Book
    {
        Title = "Mastering Integrated HTML and CSS",
        Publisher = "SybeX"
    });
}
```

code snippet TriggerDemo/DataTriggerWindow.xaml.cs

Running the application, you can see in Figure 35-21 the ListBoxItem elements that are formatted according to the publisher value.

With DataTrigger, multiple properties must be set for MultiDataTrigger (similar to Trigger and MultiTrigger).

![](img/70ec1e507fa16a933b9a183760a019c9_1072_0.png)

FIGURE 35-21

## TEMPLATES

In this chapter, you have already seen that a Button control can have any content. The content can be simple text, but you can also add a Canvas element, which can contain shapes. You can add a grid, or a video to the button. However, there is even more than that you can do with a button!

In WPF, the functionality of controls is completely separate from their look and feel. A button has a default look, but you can completely customize that look as you like with templates. WPF gives you several template types that derive from the base class FrameworkTemplate.

| TEMPLATE TYPE | DESCRIPTION |
|---|---|
| ControlTemplate | With a ControlTemplate you can specify the visual structure of a control and override the look. |
| ItemsPanelTemplate | For an ItemsControl you can specify the layout of its items by assigning an ItemsPanelTemplate. Each ItemsControl has a default ItemsPanelTemplate. For the MenuItem, it is a WrapPanel. The StatusBar uses a DockPanel, and the ListBox uses a VirtualizingStackPanel. |
| DataTemplate | DataTemplates are very useful for graphical representations of objects. Styling a ListBox, you will see that, by default, the items of the ListBox are shown according to the output of the ToString() method. By applying a DataTemplate you can override this behavior and define a custom presentation of the items. |
| HierarchicalDataTemplate | The HierarchicalDataTemplate is used for arranging a tree of objects. This control supports HeaderedItemsControls, such as TreeViewItem and MenuItem. |

## Control Templates

Previously in this chapter you've seen how the properties of a control can be styled. If setting simple properties of the controls doesn't give you the look you want, you can change the Template property. With the Template property, the complete look of the control can be customized.

The next example shows customizing buttons, and later, list boxes are customized step by step, so you can see the intermediate results of the changes.

The customization of the Button type is done in a separate resource dictionary file, Styles.xaml. Here, a style with the key name RoundedGelButton is defined.

The style GelButton sets the properties Background, Height, Foreground, and Margin, and the Template. The Template is the most interesting aspect with this style. The Template specifies a Grid with just one row and one column.

Inside this cell, you can find an ellipse with the name GelBackground. This ellipse has a linear gradient brush for the stroke. The stroke that surrounds the rectangle is very thin because the StrokeThickness is set to 0.5.

The second ellipse, GelShine, is a small ellipse where the size is defined by the Margin property and so is visible in the first ellipse. The stroke is transparent, so there is no line surrounding the ellipse. This ellipse uses a linear gradient fill brush, which goes from a light, partly transparent color to full transparency. This gives the ellipse a shimmering effect.

```xml
<ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
<Style x:Key="RoundedGelButton" TargetType="Button">
<Setter Property="Width" Value="100" />
<Setter Property="Height" Value="100" />
<Setter Property="Foreground" Value="White" />
<Setter Property="Template">
<Setter.Value>
<ControlTemplate TargetType="{x:Type Button}">
<Grid>
<Ellipse Name="GelBackground" StrokeThickness="0.5" Fill="Black">
</Ellipse.Stroke>
<LinearGradientBrush StartPoint="0,0" EndPoint="0,1">
<GradientStop Offset="0" Color="#FF7e7e7e" />
<GradientStop Offset="1" Color="Black" />
</LinearGradientBrush>
<Ellipse.Stroke>
<LinearGradientBrush StartPoint="0,0" EndPoint="0,1">
<GradientStop Offset="0" Color="#ffffffff" />
<GradientStop Offset="1" Color="Transparent" />
</LinearGradientBrush>
</Ellipse.Stroke>
</Ellipse>
</Grid>
</ControlTemplate>
</Setter.Value>
</Setter>
</Style>
</ResourceDictionary>
```

code snippet TemplateDemo/Styles.xaml

From the app.xaml file, the resource dictionary is referenced as shown:

```xml
<Application x:Class="TemplateDemo.App"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
StartupUri="MainWindow.xaml">
<Application.Resources>
<ResourceDictionary Source="Styles.xaml" />
</Application.Resources>
</Application>
```

code snippet TemplateDemo/App.xaml

Now a Button control can be associated with the style. The new look of the button is shown in Figure 35-22.

```xml
<Button Style="{StaticResource RoundedButton}" Content="Click Me!" />
```

The button now has a completely different look. However, the content that is defined with the button itself is missing. The template created previously must be extended to get the content of the Button into the new look. What needs to be added is a ContentPresenter. The ContentPresenter is the placeholder for the content of the control and defines the place where the content should be positioned. Here, the content is placed in the first row of the Grid, as are the Ellipse elements. The content property of the ContentPresenter defines what the content should be. The content is set to a TemplateBinding markup expression. TemplateBinding binds the template parent, which is the Button element in this case. {TemplateBinding Content} specifies that the value of the Content property of the Button control should be placed inside the placeholder as content. Figure 35-23 shows the result with the content shown:

![](img/70ec1e507fa16a933b9a183760a019c9_1074_0.png)

FIGURE 35-22

```xml
<Setter Property="Template">
<Setter.Value>
<ControlTemplate TargetType="{x:Type Button}">
<Grid>
<Ellipse Name="EllipseBackground" StrokeThickness="0.5" Fill="Black">
<Ellipse.Stroke>
<LinearGradientBrush StartPoint="0,0" EndPoint="0,1">
<GradientStop Offset="0" Color="#FF7e7e7e" />
<GradientStop Offset="1" Color="Black" />
</LinearGradientBrush>
</Ellipse.Stroke>
<Ellipse Margin="15,15,15,50">
```
