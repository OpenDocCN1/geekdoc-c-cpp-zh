```
object:
<TextBlock Text="{Binding Source={StaticResource rgbViewModel},
 Path=Red,
 Converter={StaticResource HexConverter}}"/> ... />
```

This binding could instead refer directly to the Slider as in the previous project, but I thought it would be better that it also refer to the RgbViewModel instance. The default OneWay mode is fine here because data only needs to go from the source to the target.

The OneWay mode is also good for the binding on the Color property of the SolidColorBrush:

```
Project: ColorScrollWithViewModel | File: BlankPage.xaml (excerpt)
<Rectangle Grid.Column="3"
 Grid.Row="0"
 Grid.RowSpan="3">
 <Rectangle.Fill>
 <SolidColorBrush Color="{Binding Source={StaticResource rgbViewModel},
 Path=Color}" />
 </Rectangle.Fill>
</Rectangle>
```

The SolidColorBrush no longer has an x:Name attribute because there's nothing in the code-behind file that refers to it.

Of course, the code in the RgbViewModel class is much longer than the ValueChanged event handler we've managed to remove from the code-behind file. I warned you at the outset that MVVM is overkill for small programs. Even in larger applications, often there's an initial price to pay for cleaner architecture, but the separation of presentation and business logic certainly has long-term advantages.

In the RgbViewModel class I made the set accessor of Color protected so that it can be accessed only from within the class. Is this really necessary? Perhaps the Color property can be defined so that an external change to the property causes new values of the Red, Green, and Blue properties to be calculated:

```
public Color Color
{
 set
 {
 if (color != value)
 {
 color = value;
 OnPropertyChanged("Color");
 this.Red = color.R;
 this.Green = color.G;
 this.Blue = color.B;
 }
 }
 get
 {
 return color;
 }
}
```