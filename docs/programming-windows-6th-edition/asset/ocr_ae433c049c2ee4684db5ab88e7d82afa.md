program is very difficult to use, and I'm pretty much at the baby stage with it at the moment.

The XAML file defines a 2-by-2 Grid, but the screen is dominated by one cell containing a large Border and a PolyLine. A vertical Slider is at the far left, and a horizontal Slider sits at the bottom. The cell in the lower-left corner is empty:

```
Project: SliderSketch | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<Grid.RowDefinitions>
<RowDefinition Height="*" />
<RowDefinition Height="Auto" />
</Grid.RowDefinitions>
<Grid.ColumnDefinitions>
<ColumnDefinition Width="Auto" />
<ColumnDefinition Width="*" />
</Grid.ColumnDefinitions>
<Slider Name="ySlider"
Grid.Row="0"
Grid.Column="0"
Orientation="Vertical"
IsSnapToTickEnabled="True"
Margin="0 18 0 0"
ValueChanged="OnSliderValueChanged" />
<Slider Name="xSlider"
Grid.Row="1"
Grid.Column="1"
Margin="18 0 0 0"
ValueChanged="OnSliderValueChanged" />
<Border Grid.Row="0"
Grid.Column="1"
BorderBrush="{StaticResource ApplicationTextBrush}"
BorderThickness="3 0 0 3"
Background="#0C0C00"
Padding="24"
SizeChanged="OnBorderSizeChanged">
<Polyline Name="polyline"
Stroke="#404040"
StrokeThickness="3"
Points="0 0" />
</Border>
</Grid>
```

It is very common for a Grid to define rows and columns at the edges using Auto and then make the whole interior as large as possible with a star specification. The content at the edges is effectively docked. Windows 8 has no DockPanel, but it's easy to mimic with Grid.

The Margin properties on the Slider controls were developed based on experimentation. For the