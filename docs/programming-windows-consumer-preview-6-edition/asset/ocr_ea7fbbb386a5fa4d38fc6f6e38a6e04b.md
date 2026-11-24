```
public class DoubleToStringHexByteConverter : IValueConverter
{
    public object Convert(object value, Type targetType, object parameter, string language)
    {
        return ((int)(double)value).ToString("X2");
    }
    public object ConvertBack(object value, Type targetType, object parameter, string language)
    {
        return value;
    }
}
```

This converter is suitable not only for formatting the tooltip value, but also for a binding converter to display the value of the Slider in the TextBlock. The following variation of the ColorScroll program shows how it's done. (To keep things simple, this version doesn't adjust for aspect ratio.) The XAML file instantiates the converter in the Resources section:

```
Project: ColorScrollWithValueConverter | File: BlankPage.xaml (excerpt)
<!-- Page.Resources -->
<local:DoubleToStringHexByteConverter x:Key="hexConverter" />
...
</Page.Resources>
```

Here is the first set of TextBlock labels and Slider. The hexConverter resource is referenced by a simple StaticResource markup extension by the Slider. The Binding on the TextBlock is broken into three lines for easy readability:

```
Project: ColorScrollWithValueConverter | File: BlankPage.xaml (excerpt)
<!-- Red -->
<TextBlock Text="Red"
Grid.Column="0"
Grid.Row="0"
Foreground="Red" />
<Slider Name="redSlider"
Grid.Column="0"
Grid.Row="1"
Grid.RowSpan="2"
TickFrequency="1"
ToolTipService.ToolTip="{StaticResource hexConverter}"
Orientation="Vertical"
Foreground="Red"
ValueChanged="OnSliderValueChanged" />
<TextBlock Text="{Binding ElementName=redSlider,
Path=Value,
Converter={StaticResource hexConverter}}"
Grid.Column="0"
Grid.Row="2"
Foreground="Red" />
```

Because the ValueChanged handler no longer needs to update the TextBlock labels, that code has been removed: