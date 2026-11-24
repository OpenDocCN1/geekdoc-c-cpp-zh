```
characterGrid.Children.Add(rectangle);
}
}
```

```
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
...
}
```

The ValueChanged handler for the Slider has the relatively easier job of inserting the correct text into the existing TextBlock elements, but there is that irksome matter of dealing with character codes above 0xFFFF:

Project: SegaSymbols | File: BlankPage.xaml.cs (excerpt)

```
void OnSliderValueChanged(object sender, RangeBaseValueChangedEventArgs args)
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
```