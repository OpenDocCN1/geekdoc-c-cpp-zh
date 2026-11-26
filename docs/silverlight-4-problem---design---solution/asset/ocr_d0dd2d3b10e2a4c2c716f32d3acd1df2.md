```
xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006">
<Grid x:Name="LayoutRoot" Background="White">
<Grid.Resources>
<Style TargetType="Button">
<Setter Property="Background" Value="Green"/>
<Setter Property="Foreground" Value="Blue"/>
<Setter Property="FontWeight" Value="Bold"/>
<Setter Property="Width" Value="200" />
<Setter Property="Height" Value="60" />
<Setter Property="Margin" Value="10" />
</Style>
<Style x:Key="ExplicitButtonStyle" TargetType="Button">
<Setter Property="Background" Value="Blue"/>
<Setter Property="Foreground" Value="Red"/>
<Setter Property="Width" Value="300" />
<Setter Property="Height" Value="100" />
</Style>
</Grid.Resources>
<StackPanel>
<Button Content="Implicitly Styled" />
<Button Content="Implicitly Styled" />
<Button Content="Implicitly Styled" />
<Button Content="Explicitly Styled" Style="{StaticResource ExplicitButtonStyle}" />
</StackPanel>
</Grid>
</UserControl>
```

As you can see, a Style has been declared without a key defined that targets Button Controls. With the new Implicit Styling feature, all button controls that are part of the Grid control will automatically inherit this style unless an explicit style declaration is added to the Button control. Figure 2-9 shows the first three Button controls all have the same Width, Height, Margin, Background, and Foreground property values whereas the lone Explicitly Styled Button control differs.

# Dynamic Theme Selection

The new Implicit Styling feature in Silverlight 4 is instrumental in allowing you a quick and easy way to let your users dynamically select an overall theme for the application. Previously, you saw that in order to use the Toolkit themes, you had to wrap all of your application controls with one of the predefined theme tags in XAML. In the latest version of the Toolkit, all of these themes have implicit styles set for all controls; dynamically changing the current theme is as simple as removing the current theme, adding a new instance of the theme the user is selecting and setting the theme's Content property to the child controls of your application. Let's take a look at an example that shows this in action.