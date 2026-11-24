1,024 possible leading surrogates, and 1,024 possible trailing surrogates, which is sufficient for the 1,048,576 codes in the range 0x10000 through 0x10FFFF. (You'll see the actual algorithm shortly.)

Text in languages that use the Latin alphabet is mostly restricted to ASCII character codes in the range 0x0020 and 0x007E, so most web pages and other files save lots of space by using a system called UTF-8 for text. UTF-8 encodes these 7-bit characters directly but uses one to three additional bytes for other Unicode characters.

Because I wrote SegeoSymbols mostly to let me examine the symbols that might be useful in application bars, the program goes up to character codes of 0x1FFFF only. The XAML file has a simple title, a Grid awaiting rows and columns to display a block of 256 characters, and a Slider.

Project: SegeoSymbols | File: BlankPage.xaml (excerpt)

```
<Page ... >
  <Page.Resources>
    <local:DoubleToStringHexByteConverter x:Key="hexByteConverter" />
  </Page.Resources>

  <Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Grid.RowDefinitions>
      <RowDefinition Height="Auto" />
      <RowDefinition Height="*" />
      <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>

    <TextBlock Name="titleText"
               Grid.Row="0"
               Text="Segeo UI Symbol"
               HorizontalAlignment="Center"
               Style="{StaticResource HeaderTextStyle}" />

    <Grid Name="characterGrid"
          Grid.Row="1"
          HorizontalAlignment="Center"
          VerticalAlignment="Center" />

    <Slider Grid.Row="2"
            Orientation="Horizontal"
            Margin="24 0"
            Minimum="0"
            Maximum="511"
            SmallChange="1"
            LargeChange="16"
            ThumbToolTipValueConverter="{StaticResource hexByteConverter}"
            ValueChanged="OnSliderValueChanged" />
  </Grid>
</Page>
```

Notice that the Slider has a Maximum value of 511, which is the maximum character code I want to display (0x1FFFF divided by 256. The DoubleToStringHexByteConverter class referenced in the Resources section is similar to one you've seen before, but it displays a couple underlines as well to be