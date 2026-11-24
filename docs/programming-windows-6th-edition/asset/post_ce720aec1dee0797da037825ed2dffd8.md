
```
<Slider Name="greenSlider"
        Grid.Column="1"
        Grid.Row="1"
        Orientation="Vertical"
        Foreground="Green"
        ValueChanged="OnSliderValueChanged" />
<TextBlock Name="greenValue"
           Grid.Column="1"
           Grid.Row="2"
           Foreground="Green" />
```

```
<!-- Blue -->
<TextBlock Text="Blue"
           Grid.Column="2"
           Grid.Row="0"
           Foreground="Blue" />
```

```
<Slider Name="blueSlider"
        Grid.Column="2"
        Grid.Row="1"
        Orientation="Vertical"
        Foreground="Blue"
        ValueChanged="OnSliderValueChanged" />
<TextBlock Name="blueValue"
           Grid.Column="2"
           Grid.Row="2"
           Foreground="Blue" />
```

```
<!-- Result -->
<Rectangle Grid.ColumnSpan="3"
           Grid.Row="0"
           Grid.RowSpan="3">
    <Rectangle.Fill>
        <SolidColorBrush x:Name="brushResult"
                         Color="Black" />
    </Rectangle.Fill>
</Rectangle>
</Grid>
```

Notice that all the TextBlock and Slider elements are given Foreground property assignments based on what color they represent.

The Rectangle at the bottom has the Grid.RowSpan attached property set to 3, indicating that it spans all three rows. The SolidColorBrush is set to Black, so that's consistent with the three initial Slider values. If you can't get everything initialized correctly in the XAML file, the constructor of the code-behind file is the place to do it.

You might wonder why the Orientation property is set on each Slider when that property is also set in the implicit Style. It turns out that in the version of Windows 8 I'm using to write this chapter, the property setting in the Style doesn't "take." It looks good in the Visual Studio preview but not when it actually runs.

All three Slider controls have the same handler for the ValueChanged event. That's in the code-behind file:

```
Project: SimpleColorScroll File: BlankPage.xaml.cs (excerpt)
public sealed partial class BlankPage : Page
{
    public BlankPage()
    {
        this.InitializeComponent();
    }

    void OnSliderValueChanged(object sender, RangeBaseValueChangedEventArgs args)
    {
        byte r = (byte)redSlider.Value;
        byte g = (byte)greenSlider.Value;
        byte b = (byte)blueSlider.Value;

        redValue.Text = r.ToString("X2");
        greenValue.Text = g.ToString("X2");
        blueValue.Text = b.ToString("X2");

        brushResult.Color = Color.FromArgb(255, r, g, b);
    }
}
```

The event handler could obtain the actual Slider firing the event with the sender argument and get the new value from the RangeBaseValueChangedEventArgs object. But regardless of which Slider actually changes value, the event handler needs to create a whole new Color value, and that requires all three values. The only somewhat wasteful part of this code is setting all three text values when only one is changing, but fixing that would require accessing the TextBlock associated with the particular Slider firing the event.

Here's one of 16,777,216 possible results:

![](img/9d61d99743d35bdf4f16b955a5508be2_162_0.png)

## Orientation and Aspect Ratios

If you run SimpleColorScroll on a tablet and rotate it into portrait mode, the layout starts to look a little funny, and even if you run it in landscape mode, a snap view might cause some of the text labels to overlap. It might make sense to add some logic in the code-behind file that adjusts the layout based on the orientation or aspect ratio of the display.

Adjusting the layout with this particular program becomes much easier if the single `Grid` is split in two, one nested in the other. The inner `Grid` has three rows and three columns for the `TextBlock` elements and `Slider` controls. The outer `Grid` has just two children: the inner `Grid` and the `Rectangle`. In landscape mode, the outer `Grid` has two columns; in portrait mode, it has two rows.

The XAML file for the OrientableColorScroll project has the same `Style` definitions as SimpleColorScroll. The outer `Grid` is shown here:

```
Project: OrientableColorScroll | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}"
      SizeChanged="OnGridSizeChanged">
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="*" />
        <ColumnDefinition x:Name="secondColDef" Width="*" />
    </Grid.ColumnDefinitions>
    <Grid.RowDefinitions>
        <RowDefinition Height="*" />
        <RowDefinition x:Name="secondRowDef" Height="0" />
    </Grid.RowDefinitions>
```

```
<Grid Grid.Row="0"
      Grid.Column="0">
...
</Grid>
<!-- Result -->
<Rectangle Name="rectangleResult"
           Grid.Column="1"
           Grid.Row="0">
<Rectangle.Fill>
<SolidColorBrush x:Name="brushResult"
                 Color="Black" />
</Rectangle.Fill>
</Rectangle>
</Grid>
```

The outer Grid has its RowDefinitions and ColumnDefinitions collections initialized for either contiguity: two columns or two rows. In each collection, the second item has been given a name so that it can be accessed from code. The second row has a height of zero, so the initial configuration assumes a landscape mode.

The inner Grid (containing the TextBlock elements and Slider controls) is always in either the first column or first row:

```
<Grid Grid.Row="0"
      Grid.Column="0">
...
</Grid>
```

Setting Grid.Row and Grid.Column attributes on a Grid always looks a little peculiar to me. They refer not to the rows and columns of this Grid but to the rows and columns of the parent Grid. The default values of these attached properties are both zero, so these particular attribute settings aren't actually required.

The Rectangle is initially in the second column and first row:

```
<Rectangle Name="rectangleResult"
           Grid.Column="1"
           Grid.Row="0">
...
</Rectangle>
```

In this version of the program the Rectangle has a name, so these attached properties can be changed from the code-behind file. This is done in the SizeChanged event handler set on the outer Grid:

```
{
    // Landscape mode
    if (args.NewSize.Width > args.NewSize.Height)
    {
        secondColDef.Width = new GridLength(1, GridUnitType.Star);
        secondRowDef.Height = new GridLength(0);

        Grid.SetColumn(rectangleResult, 1);
        Grid.SetRow(rectangleResult, 0);
    }
    // Portrait mode
    else
    {
        secondColDef.Width = new GridLength(0);
        secondRowDef.Height = new GridLength(1, GridUnitType.Star);

        Grid.SetColumn(rectangleResult, 0);
        Grid.SetRow(rectangleResult, 1);
    }
}
```

This code changes the second RowDefinition and ColumnDefinition in the outer Grid. These both apply to the Rectangle, which has its column and row attached properties changed so that it finds itself in the second column (for portrait mode) or second row (for landscape mode).

Here's the program running in a snap mode:

![](img/9d61d99743d35bdf4f16b955a5508be2_164_0.png)

When changing sizes and orientation, sometimes the Slider controls don't seem to update themselves properly, but I'm sure that won't be a problem in the release version of Windows 8.

## Slider and the Formatted String Converter

In both ColorScroll programs so far, the TextBlock labels at the bottom show the current values of the Slider in hexadecimal. It's not necessary to provide these values from the code-behind file. It could be done with a data binding from the Slider to the TextBlock. The only thing that's required is a binding converter that can convert a double into a two-digit hexadecimal string.

It's disturbing to discover that the FormattedStringConverter class I described in Chapter 4, “Presentation with Panels,” in connection with the WhatSizeWithBindingConverter project will not work in this case. You're welcome to try it out, but you'll discover (if you don't already know) that a hexadecimal formatting specification of “X2” can be used only with integral types and the Value property of the Slider is a double.

However, in this case it might make more sense to write a very short ad hoc binding converter, particularly when you realize it can be used for two purposes, as I'll discuss next.

## Tooltips and Conversions

As you manipulate the Slider controls in either ColorScroll program, you've probably noticed something peculiar: the Slider has a built-in tooltip that shows the current value in a little box. That's a nice feature except that this tooltip shows the value in decimal but the program insists on displaying the current value in hexadecimal.

If you think it's great that the Slider value is displayed in both decimal and hexadecimal, skip to the next section. If you'd prefer that the two values be consistent—and that they both display the value in hexadecimal—you'll be pleased to know that the Slider defines a ThumbToolTipValueConverter property that lets you supply a class that performs the formatting you want. This class must implement the IValueConverter interface, which is the same interface you implement to write binding converters.

However, a converter class for the ThumbToolTipValueConverter property can't be as sophisticated as a converter class for a data binding because you don't have the option of supplying a parameter for the conversion. On the plus side, the converter class can be very simple and do only what is required for the particular case.

The ColorScrollWithValueConverter project defines a converter dedicated to converting a double to a two-color string indicating the value in hexadecimal. The name of this class is almost longer than the actual code:

```
Project: ColorScrollWithValueConverter | File: DoubleToStringHexByteConverter.cs
using System;
using Windows.UI.Xaml.Data;
namespace ColorScrollWithValueConverter
{
```
