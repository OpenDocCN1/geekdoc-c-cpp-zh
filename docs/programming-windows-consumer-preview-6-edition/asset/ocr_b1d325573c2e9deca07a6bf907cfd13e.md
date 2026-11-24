```
(obj as GradientButton).OnColorChanged(args);
}

void OnColorChanged(DependencyPropertyChangedEventArgs args)
{
    if (args.Property == Color1Property)
        gradientStop1.Color = (Color)args.NewValue;

    if (args.Property == Color2Property)
        gradientStop2.Color = (Color)args.NewValue;
}
```

There are some alternate ways of writing the property-changed handler. If you specify separate handlers for each property, you don't need to look at the Property property of the event arguments. Rather than access the NewValue property, you can just get the value of the property from the class, for example:

```
gradientStop1.Color = this.Color1;
```

The Color1 property has already been set to the new value by the time the property-changed handler is called.

The XAML file in this project defines a couple styles, one with Setter elements for Color1 and Color2, and applies these styles to two instances of GradientButton. Any reference to GradientButton in this XAML file must be preceded by the local XML namespace that is associated with the DependencyProperties namespace in which GradientButton is defined. Notice the local prefix in both the TargetType of the Style and when the buttons are instantiated:

Project: DependencyProperties File: BlankPage.xaml (excerpt)

```
<Page ...
    xmlns:... >
    ...
    <Style x:Key="baseButtonStyle" TargetType="local:GradientButton">
        <Setter Property="FontSize" Value="48" />
        <Setter Property="HorizontalAlignment" Value="Center" />
        <Setter Property="Margin" Value="0 12" />
    </Style>

    <Style x:Key="blueRedButtonStyle"
           TargetType="local:GradientButton"
           BasedOn="{StaticResource baseButtonStyle}">
        <Setter Property="Color1" Value="Blue" />
        <Setter Property="Color2" Value="Red" />
    </Style>
</Page.Resources>

<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <StackPanel>
```