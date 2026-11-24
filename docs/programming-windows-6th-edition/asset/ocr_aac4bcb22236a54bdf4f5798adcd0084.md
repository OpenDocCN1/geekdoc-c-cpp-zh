```
Margin="7 0 0 0" />
</StackPanel>
</Border>
</UserControl>
```

All the two-way bindings strongly suggest that the DataContext is set to an instance of AppSettings, just like BlankPage. It's actually the same instance of AppSettings, which means that any changes in this dialog are automatically applied to the program.

This means that you can't make a bunch of changes in the dialog and hit Cancel. There is no Cancel button. To compensate, it might make sense for a dialog to have a Defaults button that restores everything to its factory-new condition.

A significant chunk of the XAML file is devoted to the four EditOrientationRadioButton controls. The content of each of these is a StackPanel with two bordered TextBlock elements, to create a little graphic that resembles the four layout options you saw in the earlier screen shot (that is, the third screen shot in the "Controls for XamlCruncher" section).

The dialog contains three instances of ToggleSwitch. By default, the OnContent and OffContent properties are set to the text string "On" and "Off", but I thought "Show" and "Hide" were better for the ruler and grid displays.

ToggleSwitch also has a Header property that displays text above the switch. In the screen shot I just referred to, the labels "Automatic persing", "Ruler", and "Grid lines" are all displayed by the ToggleSwitch. I thought the labels looked good, so I made an effort to duplicate the font and placement with the Style labeled as "DialogCaptionTextStyle."

A Slider is used to set the font size, which might seem reasonable, but I though also use a Slider to set the number of tab spaces, which I'll admit doesn't seem reasonable at all. Even though the AppSettings class defines the TabSpaces property as an integer, the binding with the Value property of the Slider works readily, and the Slider proves to be a convenient way to change the property.

The only chore left for the code-behind file is to manage the RadioButton controls:

```
Project: XamlCruncher | File: SettingsDialog.xaml.cs
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
namespace XamlCruncher
{
    public sealed partial class SettingsDialog : UserControl
    {
        public SettingsDialog()
        {
            this.InitializeComponent();
            Loaded += OnLoaded;
        }
    }

    // Initialize RadioButton for edit orientation
    void OnLoaded(object sender, RoutedEventArgs args)
```