![](bbox=[0.33, 0.07, 0.67, 0.19])

FIGURE 21.17 A custom button template assigned to a button.

# LISTING 21.2 Replacing a Button's Template

Click here to view code image

```
<Window x:Class="ContosoAvalon.CustomLook"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/x:"
    Title="CustomLook" Height="300" Width="300"
    Background="#F8F8F8">
<Window.Resources>
<ControlTemplate x:Key="OvalButtonTemplate">
<Canvas Width="100" Height="25" Margin="2">
<Rectangle x:Name="BaseRectangle"
Canvas.Top="0" RadiusX="25"
RadiusY="25" Width="100" Height="40"
Stroke="DarkGray"
StrokeThickness="1">
<Rectangle.Fill>
<LinearGradientBrush>
<LinearGradientBrush.GradientStop:
Color="Gray" />
<GradientStop Offset="1"
Color="LightGray" />
</LinearGradientBrush.GradientStop>
</LinearGradientBrush>
</Rectangle.Fill>
</Rectangle>
<TextBlock Canvas.Top="5" Height="40"
Width="100" FontSize="20"
TextAlignment="Center">OK</TextBlock>
</Canvas>
</ControlTemplate>
</Window.Resources>
<Canvas>
<Button Canvas.Left="49" Canvas.Top="44"
Height="38" Name="button1"
Width="93" Template="{StaticResource
OvalButtonTemplate}" />
</Canvas>
</Window>
```