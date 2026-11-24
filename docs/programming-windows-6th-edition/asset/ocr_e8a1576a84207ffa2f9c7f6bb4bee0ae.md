have to supply a template for it. Like RangeBase, ScrollBar is defined in the Windows.UI.Xaml.Controls.Primitives namespace, indicating that it's not something application programmers normally use.

For virtually all applications involving choosing from a range of values, ScrollBar has been replaced with Slider, and with touch interfaces, Slider has become simpler than ever. In its default manifestation, Slider has no arrows. It simply jumps to the value corresponding to the point where you touch the Slider or drag your finger or mouse.

The Value property of the Slider can change either programmatically or through user manipulation. To obtain a notification when the Value property changes, attach an event handler for the ValueChanged event, such as shown in the SliderEvents project:

```
Project: SliderEvents | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <StackPanel>
        <Slider ValueChanged="OnSliderValueChanged" />
        <TextBlock HorizontalAlignment="Center"
                   FontSize="48" />
        <Slider ValueChanged="OnSliderValueChanged" />
        <TextBlock HorizontalAlignment="Center"
                   FontSize="48" />
    </StackPanel>
</Grid>
```

Both Slider controls here share the same event handler. The idea behind this simple program is that the current Value of each Slider is displayed by the TextBlock below it. This might be considered somewhat challenging when you notice that nothing in this XAML file is assigned a name. However, the event handler makes a few assumptions. It assumes that the parent to the Slider is a Panel, and the next child in this Panel is a TextBlock:

```
Project: SliderEvents | File: BlankPage.xaml.cs (excerpt)
void OnSliderValueChanged(object sender, RangeBaseValueChangedEventArgs args)
{
    Slider slider = sender as Slider;
    Panel parentPanel = slider.Parent as Panel;
    int childIndex = parentPanel.Children.IndexOf(slider);
    TextBlock txtblk = parentPanel.Children[childIndex + 1] as TextBlock;
    txtblk.Text = args.NewValue.ToString();
}
```

This little bit of “trickery” is merely to demonstrate that there’s more than one way to access elements in the visual tree. In the final step, the Text property of the TextBlock is assigned the NewValue argument from the event arguments, converted to a string. Equally valid would be using the Value property of the Slider:

```
txtblk.Text = slider.Value.ToString();
```