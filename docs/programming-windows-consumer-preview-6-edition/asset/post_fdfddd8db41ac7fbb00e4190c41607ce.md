
```
{
    set
    {
        if (SetProperty<double>(ref red, value))
            Calculate();
    }
    get
    {
        return red;
    }
}

public double Green
{
    set
    {
        if (SetProperty<double>(ref green, value))
            Calculate();
    }
    get
    {
        return green;
    }
}

public double Blue
{
    set
    {
        if (SetProperty<double>(ref blue, value))
            Calculate();
    }
    get
    {
        return blue;
    }
}

public Color Color
{
    set
    {
        if (SetProperty<Color>(ref color, value))
        {
            this.Red = value.R;
            this.Green = value.G;
            this.Blue = value.B;
        }
    }
    get
    {
        return color;
    }
}
```

```
void Calculate()
{
    this.Color = Color.FromArgb(255, (byte)this.Red, (byte)this.Green, (byte)this.Blue);
}
}
```

This form of the INotifyPropertyChanged implementation is somewhat cleaner and certainly sleeker. I'll use this version in the ColorScrollWithDataContext project in the next section.

## The DataContext Property

So far you've seen three ways to specify a source object in a binding. ElementName is ideal for referencing a named element in XAML, and RelativeSource allows a binding to reference a property in the target object. (RelativeSource actually has a more important but also more esoteric use that you'll discover in a future chapter.) The third option is the Source property, which is generally used with StaticResource for accessing an object in the Resources collection.

There's a fourth way to specify a binding source: if ElementName, RelativeSource, and Source are all null, the Binding object checks the DataContext property of the binding target.

The DataContext property is defined by FrameworkElement, and it has the wonderful (and essential) characteristic of propagating down through the visual tree. Not many properties propagate through the visual tree in this way. Foreground and all the font-related properties do so, but not many others. DataContext is one of the big exceptions to the rule.

The constructor of a code-behind file can instantiate a View Model and set that instance to the DataContext of the page. Here's how it's done in the BlankPage.xaml.cs file of the ColorScrollWithDataContext project:

```
Project: ColorScrollWithDataContext | File: BlankPage.xaml.cs
public BlankPage()
{
    this.InitializeComponent();
    this.DataContext = new RgbViewModel();
    // Initialize to highlight color
    (this.DataContext as RgbViewModel).Color =
        (this.Resources["ControlHighlightBrush"] as SolidColorBrush).Color;
}
```

Instantiating the View Model in code might be necessary or desirable for one reason or another. Perhaps the View Model has a constructor that requires an argument. That's something XAML can't do.

Notice that I've also taken the opportunity to test the setability of the Color property by initializing it to the system highlight color.

One big advantage to the DataContext approach is the simplification of the data bindings. Since they no longer require Source settings, they can look like this:

```
<Slider Value="{Binding Path=Red, Mode=TwoWay}" />
```

Moreover, if the Path item is the first item in the binding markup, the Path= part can be removed:

```
<Slider Value="{Binding Red, Mode=TwoWay}" />
```

Now that's a simple Binding syntax!

You can remove the Path= part of any binding specification regardless of the source, but only if Path is the first item. Whenever I use Source or ElementName, I prefer for that part of the Binding specification to appear first, so I'll drop Path= only when the DataContext comes into play.

Here's an excerpt from the XAML file showing the new bindings. They've become so short that I've stopped breaking them into multiple lines:

```
Project: ColorScrollWithDataContext | File: BlankPage.xaml (excerpt)
<!-- Red -->
<TextBlock Text="Red"
 Grid.Column="0"
 Grid.Row="0"
 Foreground="Red" />
<Slider Grid.Column="0"
 Grid.Row="1"
 Value="{Binding Red, Mode=TwoWay}"
 ThumbToolTipValueConverter="{StaticResource hexConverter}"
 Orientation="Vertical"
 Foreground="Red" />
<TextBlock Text="{Binding Red, Converter={StaticResource hexConverter}}"
 Grid.Column="0"
 Grid.Row="2"
 Foreground="Red" />
<!-- Result -->
<Rectangle Grid.Column="3"
 Grid.Row="0"
 Grid.RowSpan="3">
 <Rectangle.Fill>
  <SolidColorBrush Color="{Binding Color}" />
 </Rectangle.Fill>
</Rectangle>
```

It's possible to mix the two approaches. For example, you can instantiate the View Model in the Resource collection of the XAML file:

```
<Page.Resources>
 ...
 <local:RgbViewModel x:Key="rgbViewModel" />
 ...
</Page.Resources>
```

Then at the earliest convenient place in the visual tree, you can set a `DataContext` property:

```
<Grid ... DataContext="{StaticResource rgbViewModel}" ... >
```

Or:

```
<Grid ... DataContext="{Binding Source={StaticResource rgbViewModel}}" ... >
```

The second form is particularly useful if you want to set the `DataContext` to a property of the View Model. You'll see examples when I begin discussing collections.

### Bindings and TextBox

One of the big advantages to isolating underlying business logic is the ability to completely revamp the user interface without touching the View Model. For example, suppose you want a color-selection program that is similar to ColorScroll but where each color component is entered in a `TextBox`. Such a program might be a little clumsy to use, but it should be possible.

The ColorTextBoxes project has the same `RgbViewModel` class as the ColorScrollWithDataContext program. The code-behind file has the same constructor as that project as well:

```
Project: ColorTextBoxes | File: BlankPage.xaml.cs (excerpt)

public BlankPage()
{
    this.InitializeComponent();
    this.DataContext = new RgbViewModel();

    // Initialize to highlight color
    (this.DataContext as RgbViewModel).Color =
        (this.Resources["ControlHighlightBrush"] as SolidColorBrush).Color;
}
```

The XAML file instantiates three `TextBox` controls and defines data bindings between the `Red`, `Green`, and `Blue` properties of `RgbViewModel`:

```
Project: ColorTextBoxes | File: BlankPage.xaml (excerpt)

<Page ... >
    <Style TargetType="TextBlock">
        <Setter Property="FontSize" Value="24" />
        <Setter Property="Margin" Value="24 0 0 0" />
        <Setter Property="VerticalAlignment" Value="Center" />
    </Style>

    <Style TargetType="TextBox">
        <Setter Property="Margin" Value="24 48 96 48" />
        <Setter Property="VerticalAlignment" Value="Center" />
    </Style>
</Page.Resources>

<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="*" />
        <ColumnDefinition Width="*" />
    </Grid.ColumnDefinitions>

    <Grid Grid.Column="0">
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto" />
            <RowDefinition Height="Auto" />
            <RowDefinition Height="Auto" />
        </Grid.RowDefinitions>

        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="Auto" />
            <ColumnDefinition Width="*" />
        </Grid.ColumnDefinitions>

        <TextBlock Text="Red: "
            Grid.Row="0"
            Grid.Column="0" />

        <TextBox Text="{Binding Red, Mode=TwoWay}"
            Grid.Row="0"
            Grid.Column="1" />

        <TextBlock Text="Green: "
            Grid.Row="1"
            Grid.Column="0" />

        <TextBox Text="{Binding Green, Mode=TwoWay}"
            Grid.Row="1"
            Grid.Column="1" />

        <TextBlock Text="Blue: "
            Grid.Row="2"
            Grid.Column="0" />

        <TextBox Text="{Binding Blue, Mode=TwoWay}"
            Grid.Row="2"
            Grid.Column="1" />
    </Grid>

    <!-- Result -->
    <Rectangle Grid.Column="1">
        <Rectangle.Fill>
            <SolidColorBrush Color="{Binding Color}" />
        </Rectangle.Fill>
    </Rectangle>
</Grid>

</Page>
```
