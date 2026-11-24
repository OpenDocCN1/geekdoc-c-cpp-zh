</Page.Resources>

Then at the earliest convenient place in the visual tree, you can set a `DataContext` property:

<Grid ... DataContext="{StaticResource rgbViewModel}" ... >

Or:

<Grid ... DataContext="{Binding Source={StaticResource rgbViewModel}}" ... >

The second form is particularly useful if you want to set the `DataContext` to a property of the View Model. You'll see examples when I begin discussing collections.

# # Bindings and TextBox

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
```