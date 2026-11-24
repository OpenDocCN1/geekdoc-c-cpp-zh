
1,024 possible leading surrogates, and 1,024 possible trailing surrogates, which is sufficient for the 1,048,576 codes in the range 0x10000 through 0x10FFFF. (You'll see the actual algorithm shortly.)

Text in languages that use the Latin alphabet is mostly restricted to ASCII character codes in the range 0x0020 and 0x007E, so most web pages and other files save lots of space by using a system called UTF-8 for text. UTF-8 encodes these 7-bit characters directly but uses one to three additional bytes for other Unicode characters.

Because I wrote SegoeSymbols mostly to let me examine the symbols that might be useful in application bars, the program goes up to character codes of 0x1FFFF only. The XAML file has a simple title, a Grid awaiting rows and columns to display a block of 256 characters, and a Slider:

```
Project: SegoeSymbols | File: BlankPage.xaml (excerpt)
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
                   Text="Segoe UI Symbol"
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

Notice that the Slider has a Maximum value of 511, which is the maximum character code I want to display (0x1FFFF divided by 256). The DoubleToStringHexByteConverter class referenced in the Resources section is similar to one you've seen before, but it displays a couple underlines as well to be consistent with the screen visuals:

```csharp
Project: SegoeSymbols | File: DoubleToStringHexByteConverter.cs (excerpt)
public class DoubleToStringHexByteConverter : IValueConverter
{
    public object Convert(object value, Type targetType, object parameter, string language)
    {
        return ((int)(double)value).ToString("X2") + "___";
    }

    public object ConvertBack(object value, Type targetType, object parameter, string language)
    {
        return value;
    }
}
```

Each Slider value corresponds to a display of 256 characters in a 16 × 16 array. The code to build the Grid that displays these 256 characters is rather messy because I decided that there should be lines between all the rows and columns of characters and that these lines should have their own rows and columns in the Grid.

```csharp
Project: SegoeSymbols | File: BlankPage.xaml.cs (excerpt)
public sealed partial class BlankPage : Page
{
    const int CellSize = 36;
    const int LineLength = (CellSize + 1) * 16 + 18;
    FontFamily symbolFont = new FontFamily("Segoe UI Symbol");

    TextBlock[] txtblkColumnHeads = new TextBlock[16];
    TextBlock[,] txtblkCharacters = new TextBlock[16, 16];

    public BlankPage()
    {
        this.InitializeComponent();

        for (int row = 0; row < 34; row++)
        {
            RowDefinition rowdef = new RowDefinition();

            if (row == 0 || row % 2 == 1)
            rowdef.Height = GridLength.Auto;
            else
            rowdef.Height = new GridLength(CellSize, GridUnitType.Pixel);

            characterGrid.RowDefinitions.Add(rowdef);

            if (row == 0 && row % 2 == 0)
            {
            TextBlock txtblk = new TextBlock
            {
            Text = (row / 2 - 1).ToString("X1"),
            VerticalAlignment = VerticalAlignment.Center
            };
            Grid.SetRow(txtblk, row);
            Grid.SetColumn(txtblk, 0);
            characterGrid.Children.Add(txtblk);
            }

            if (row % 2 == 1)
            {
                Rectangle rectangle = new Rectangle
                {
                    Stroke = this.Foreground,
                    StrokeThickness = row == 1 || row == 33 ? 1.5 : 0.5,
                    Height = 1
                };
                Grid.SetRow(rectangle, row);
                Grid.SetColumn(rectangle, 0);
                Grid.SetColumnSpan(rectangle, 34);
                characterGrid.Children.Add(rectangle);
            }
        }

        for (int col = 0; col < 34; col++)
        {
            ColumnDefinition coldef = new ColumnDefinition();
            if (col == 0 || col % 2 == 1)
                coldef.Width = GridLength.Auto;
            else
                coldef.Width = new GridLength(CellSize);
            characterGrid.ColumnDefinitions.Add(coldef);

            if (col == 1 && col % 2 == 0)
            {
                TextBlock txtblk = new TextBlock
                {
                    Text = "0" + (col / 2 - 1).ToString("X1") + "-",
                    HorizontalAlignment = HorizontalAlignment.Center
                };
                Grid.SetRow(txtblk, 0);
                Grid.SetColumn(txtblk, col);
                characterGrid.Children.Add(txtblk);
                txtblkColumnHeads[col / 2 - 1] = txtblk;
            }

            if (col % 2 == 1)
            {
                Rectangle rectangle = new Rectangle
                {
                    Stroke = this.Foreground,
                    StrokeThickness = col == 1 || col == 33 ? 1.5 : 0.5,
                    Width = 1
                };
                Grid.SetRow(rectangle, 0);
                Grid.SetColumn(rectangle, col);
                Grid.SetRowSpan(rectangle, 34);
                characterGrid.Children.Add(rectangle);
            }
        }

        for (int col = 0; col < 16; col++)
            for (int row = 0; row < 16; row++)
            {
                TextBlock txtblk = new TextBlock
                {
                    Text = ((char)(16 * col + row)).ToString(),
                    FontFamily = symbolFont,
                    FontSize = 24,
                    HorizontalAlignment = HorizontalAlignment.Center,
                    VerticalAlignment = VerticalAlignment.Center
                };
                Grid.SetRow(txtblk, 2 * row + 2);
                Grid.SetColumn(txtblk, 2 * col + 2);
                characterGrid.Children.Add(txtblk);
                txtblkCharacters[col, row] = txtblk;
            }
    }
}
...
} } }
```

The ValueChanged handler for the Slider has the relatively easier job of inserting the correct text into the existing TextBlock elements, but there is that irksome matter of dealing with character codes above 0xFFFF:

```csharp
Project: SegoeSymbols | File: BlankPage.xaml.cs (excerpt)
void OnSliderValueChanged(object sender, RangeBaseValueChangedEventArgs args)
{
    int baseCode = 256 * (int)args.NewValue;

    for (int col = 0; col < 16; col++)
    {
        txtblkColumnHeads[col].Text = (baseCode / 16 + col).ToString("X3") + " -";

        for (int row = 0; row < 16; row++)
        {
            int code = baseCode + 16 * col + row;
            string strChar = null;

            if (code < 0xFFFF)
            {
                strChar = ((char)code).ToString();
            }
            else
            {
                code -= 0x10000;
                int lead = 0xD800 + code / 1024;
                int trail = 0xDC00 + code % 1024;
                strChar = (char)lead + (char)trail;
            }

            txtblkCharacters[col, row].Text = strChar;
        }
    }
}
```

Four statements towards the end of the handler demonstrate the mathematics that separate a Unicode character code between 0x10000 and 0x10FFFF into two 10-bit values to construct leading and trailing surrogates, which in sequence in a string define a single character.

If you're the type of person who prefers not witnessing how sausage is made, you can replace those four lines with:

```csharp
strChar = Char.ConvertFromUtf32(code);
```

For a 16-bit code, Char.ConvertFromUtf32 returns a string consisting of one character; for codes above 0xFFFF, the string has two characters. Passing the method a surrogate code (0xD800 through 0xDFFF) raises an exception.

The areas that are of most interest in constructing application bar buttons begin at 0xE100 (the private use area used by the Segoe UI Symbol font) and 0x1F300 (emoji). Here's the first screen of the emoji characters:

![](img/6954614f8f991964a7238f0df4510617_237_0.png)

You can specify a character beyond 0xFFFF in XAML like so:

```
<TextBlock FontFamily="Segoe UI Symbol"
FontSize="24"
Text="&#x1F387;" />
```

That's the saxophone symbol. The Visual Studio designer will complain upon encountering a five-digit character code, but it will compile the application regardless and Windows 8 will run it.
