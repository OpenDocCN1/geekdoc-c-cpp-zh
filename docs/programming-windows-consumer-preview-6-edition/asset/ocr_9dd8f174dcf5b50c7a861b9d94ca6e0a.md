actually runs.

All three Slider controls have the same handler for the ValueChanged event. That's in the code-behind file:

```
Project: SimpleColorScroll | File: BlankPage.xaml.cs (excerpt)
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