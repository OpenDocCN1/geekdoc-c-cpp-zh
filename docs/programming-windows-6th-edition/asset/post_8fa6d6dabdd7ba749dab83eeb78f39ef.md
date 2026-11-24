
There are others, but they have restrictions that prevent them from being used except in controls of type ItemsControl (which I'll discuss in a future chapter). I'll save the Grid for Chapter 5, "Control Interaction," and I'll cover the other three here.

Of these standard panels, the StackPanel is certainly the easiest to use. Like the name suggests, it stacks its children, but defaults vertically. The children can be different heights, but each child gets only as much height as it needs. The SimpleVerticalStack program shows how it's done:

Project: SimpleVerticalStack | File: BlankPage.xaml (excerpt)

```
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <StackPanel>
        <TextBlock Text="Right-Aligned Text"
            FontSize="48"
            HorizontalAlignment="Right" />
        <Image Source="http://www.charlespetzold.com/pw6/PetzoldJersey.jpg"
            Stretch="None" />
        <TextBlock Text="Figure 1. Petzold heading to the basketball court"
            FontSize="24"
            HorizontalAlignment="Center" />
        <Ellipse Stroke="Red"
            StrokeThickness="12"
            Fill="Blue" />
        <TextBlock Text="Left-Aligned Text"
            FontSize="36"
            HorizontalAlignment="Left" />
    </StackPanel>
</Grid>
```

In XAML the children of the StackPanel are simply listed in order, and that's how they appear on the screen:

![](img/9d61d99743d35bdf4f16b955a5508be2_113_0.png)

Notice that I made this StackPanel a child of the Grid. Panels can be nested, and they very often are nested. In this particular case I could have replaced the Grid with StackPanel and set that same Background property on it.

Each element in the StackPanel gets only as much height as it needs but can stretch to the panel's full width, as demonstrated by the first and last TextBlock aligned to the right and left. In a vertical StackPanel, any VerticalAlignment settings on the children are irrelevant and are basically ignored.

Notice that the Stretch property of the Image element is set to None to display the bitmap in its pixel dimensions. If left at its default value of Uniform, the Image is stretched to the width of the StackPanel (which is the same as the width of the Page) and its vertical dimension increases proportionally. This might cause all the elements below the Image to be pushed right off the bottom and into the bit bucket.

The XAML also includes an Ellipse. What happened to it? Like all the other children of the StackPanel, the Ellipse is given only as much vertical space as it needs, and it really doesn't need any, so it shrinks to nothing. If you want the Ellipse to be visible, give it at least a nonzero Height, for example, 48:

![](img/9d61d99743d35bdf4f16b955a5508be2_114_0.png)

If you also set the Stretch property of the Ellipse to Uniform, you'll get a circle rather than a very wide ellipse.

This StackPanel occupies the entire page. How do I know this? When experimenting with panels, one very useful technique is to give each panel a unique Background so that you can see the real estate that the panel occupies on the screen. For example:

```
<StackPanel Background="Blue">
```

Like all other FrameworkElement derivatives, StackPanel also has HorizontalAlignment and VerticalAlignment properties. When set to nondefault values, these properties cause the StackPanel to tightly hug its contents, and the change can be dramatic. Here's what it looks like with the StackPanel getting a Background of Blue and HorizontalAlignment and VerticalAlignment values of Center:

![](img/9d61d99743d35bdf4f16b955a5508be2_115_0.png)

## Horizontal Stacks

It is also possible to use `StackPanel` to stack elements horizontally by setting its `Orientation` property to `Horizontal`. The `SimpleHorizontalStack` program shows an example:

Project: SimpleHorizontalStack | File: BlankPage.xaml (excerpt)

```
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <StackPanel Orientation="Horizontal"
        VerticalAlignment="Center"
        HorizontalAlignment="Center">
        <TextBlock Text="Rectangle: "
            VerticalAlignment="Center" />
        <Rectangle Stroke="Blue"
            Fill="Red"
            Width="72"
            Height="72"
            Margin="12 0"
            VerticalAlignment="Center" />
        <TextBlock Text="Ellipse: "
            VerticalAlignment="Center" />
        <Ellipse Stroke="Red"
            Fill="Blue"
            Width="72"
            Height="72"
            Margin="12 0"
            VerticalAlignment="Center" />
        <TextBlock Text="Petzold: "
            VerticalAlignment="Center" />
        <Image Source="http://www.charlespetzold.com/pw6/PetzoldJersey.jpg"
            Stretch="Uniform"
            Width="72"
            Margin="12 0"
            VerticalAlignment="Center" />
    </StackPanel>
</Grid>
```

Here it is:

![](img/9d61d99743d35bdf4f16b955a5508be2_116_0.png)

You might question the apparently excessive number of alignment settings. Try removing all the VerticalAlignment and HorizontalAlignment settings, and the result looks like this:

![](img/9d61d99743d35bdf4f16b955a5508be2_117_0.png)

The StackPanel is now occupying the entire page, and each of the individual elements is occupying the full height of the StackPanel. TextBlock aligns itself at the top, and the other elements are in the center. Setting the HorizontalAlignment and VerticalAlignment settings of the Panel to Center tightens up the space the panel occupies and moves it to the center of the display, like this:

![](img/9d61d99743d35bdf4f16b955a5508be2_117_1.png)

The height of the StackPanel is now governed by the height of its tallest element, but all the elements are stretched to that height. To center all the elements relative to each other, the easiest approach is to give them all VerticalAlignment settings of Center.

## WhatSize with Bindings (and a Converter)

In Chapter 3 I discussed how the WhatSize program couldn't accommodate a data binding because the Text property in the Run class isn't a dependency property. Only dependency properties can be targets of data bindings.

Fortunately, for single lines of text, you can mimic multiple Run objects with multiple TextBlock elements in a horizontal StackPanel. Here's WhatSizeWithBindings:

Project: WhatSizeWithBindings | File: BlankPage.xaml (excerpt)

```xaml
<Page
    x:Class="WhatSizeWithBindings.BlankPage"
    ...
    FontSize="36"
    Name="page">

    <Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
        <StackPanel Orientation="Horizontal"
                    HorizontalAlignment="Center"
                    VerticalAlignment="Top">
            <TextBlock Text="&quot;" FontSize="24" />
            <TextBlock Text="{Binding ElementName=page, Path=ActualWidth}" />
            <TextBlock Text=" pixels &#x2014;" />
        </StackPanel>

        <StackPanel HorizontalAlignment="Center"
                    VerticalAlignment="Center">
            <TextBlock Text="&#x2192;" FontSize="24" TextAlignment="Center" />

            <StackPanel Orientation="Horizontal"
                        HorizontalAlignment="Center">
                <TextBlock Text="{Binding ElementName=page, Path=ActualHeight}" />
                <TextBlock Text=" pixels" />
            </StackPanel>
        </StackPanel>

        <TextBlock Text="&#x2194;" FontSize="24" TextAlignment="Center" />
    </StackPanel>
    </Grid>
</Page>
```

Notice that the root element is now given a name of page, which is referenced in the two data bindings to obtain the ActualWidth and ActualHeight properties. The big advantage over the previous version is that there's no longer any need for an event handler in the code-behind file. And here it is:

![](img/9d61d99743d35bdf4f16b955a5508be2_119_0.png)

No? You don't like that it's accurate to a millionth of a pixel?

The problem, of course, is that ActualWidth and ActualHeight are double values, and when these values are converted to strings for the Text property of TextBlock, this is what sometimes happens.

In cases like this, it is possible to supply a little piece of code to the Binding object so that it performs the data conversion in exactly the way you want. The Binding class has a property named Converter of type IValueConverter, an interface with two methods named Convert (to convert from a binding source to a binding target) and ConvertBack (for a conversion from the target back to the source in a two-way binding).

To create your own custom converter, you'll need to derive a class from IValueConverter and to fill in the two methods. Here's an example that shows these methods doing nothing:

```
public class NothingConverter : IValueConverter
{
    public object Convert(object value, Type targetType, object parameter, string language)
    {
        return value;
    }

    public object ConvertBack(object value, Type targetType, object parameter, string language)
    {
        return value;
    }
}
```

If you'll be using the binding only in a one-way mode, you can ignore the ConvertBack method. In the Convert method, the value argument is the value coming from the source. In the WhatSize example, this is a double. The TargetType is the type of the target—in the WhatSize example, a string.
