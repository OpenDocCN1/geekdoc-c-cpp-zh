```
<UserControl x:Class="ColorSelectorExtension.ColorSelectorToolWindowControl "
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
Background="{DynamicResource VsBrush.Window}"
Foreground="{DynamicResource VsBrush.WindowText}"
mc:Ignorable="d"
d:DesignHeight="350" d:DesignWidth="300"
Name="MyToolWindow">
<Grid>
<StackPanel Orientation="Vertical">
<TextBlock Margin="10" HorizontalAlignment="Center">
Color Selector Tool Window</TextBlock>
<Image Name="ImagePalette" Source="color-spectrum.jpg"
Margin="10" MouseMove="ImagePalette_MouseMove"
MouseDown="ImagePalette_MouseDown" />
<TextBlock Name="TextBlockRGB" HorizontalAlignment="Center"
Margin="10"(R, G, B values)</TextBlock>
<Border Name="BorderSelectedColor" Height="25"
Margin="10,0,10,10" Background="Transparent" />
<TextBlock Name="TextBlockCode" HorizontalAlignment="Center"
Margin="10">(code goes here)</TextBlock>
</StackPanel>
</Grid>
</UserControl>
```