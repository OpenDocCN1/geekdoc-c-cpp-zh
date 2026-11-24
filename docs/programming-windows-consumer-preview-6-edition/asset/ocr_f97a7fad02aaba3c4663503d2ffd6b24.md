```
// Initialize to highlight color
rgbViewModel.Color = (this.Resources["ControlHighlightBrush"] as SolidColorBrush).Color;
}

void OnRgbViewModelPropertyChanged(object sender, PropertyChangedEventArgs args)
{
    switch (args.PropertyName)
    {
        case "Red":
            redTextBox.Text = rgbViewModel.Red.ToString("F0");
            break;

        case "Green":
            greenTextBox.Text = rgbViewModel.Green.ToString("F0");
            break;

        case "Blue":
            blueTextBox.Text = rgbViewModel.Blue.ToString("F0");
            break;
    }
}
```

```
void OnTextBoxTextChanged(object sender, TextChangedEventArgs args)
{
    byte value;

    if (sender == redTextBox && Validate(redTextBox, out value))
        rgbViewModel.Red = value;

    if (sender == greenTextBox && Validate(greenTextBox, out value))
        rgbViewModel.Green = value;

    if (sender == blueTextBox && Validate(blueTextBox, out value))
        rgbViewModel.Blue = value;
}
```

```
bool Validate(TextBox textbox, out byte value)
{
    bool valid = byte.TryParse(textbox.Text, out value);
    textbox.Foreground = valid ? textBoxTextBrush : textBoxErrorBrush;
    return valid;
}
```

The Validate method uses the standard TryParse method to convert the text into a byte value. If successful, the View Model is updated with the value. If not, the text is displayed in red, indicating a problem.

This works well except when the numbers being entered are preceded with leading blanks or zeros. For example, suppose you type 0 in the first TextBox. That's a valid byte, so the Red property in RgbViewModel is updated with this value, which triggers a PropertyChanged method, and the TextBox is assigned a Text value of "0". No problem. Now type a 5. The TextBox contains "05". The TryParse method considers this to be a valid byte string, and the Red property is updated with the value 5. Now