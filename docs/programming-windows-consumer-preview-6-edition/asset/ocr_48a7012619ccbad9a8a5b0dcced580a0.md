# The Settings Dialog

When the user clicks the Options button, the handler instantiates a `UserControl` derivative named `SettingsDialog` and makes it the child of a `Popup`. Among these options is the orientation of the display. You'll recall I defined an `EditOrientation` enumeration for the four possibilities. Accordingly, the project also contains an `EditOrientationRadioButton` for storing one of the four values as a custom tag:

```
Project: XamlCruncher | File: EditOrientationRadioButton.cs
using Windows.UI.Xaml.Controls;
namespace XamlCruncher
{
    public class EditOrientationRadioButton : RadioButton
    {
        public EditOrientation EditOrientationTag { set; get; }
    }
}
```

The SettingsDialog.xaml file arranges all the controls in a `StackPanel`:

```
Project: XamlCruncher | File: SettingsDialog.xaml (excerpt)
<UserControl ...>
    <UserControl.Resources>
        <Style x:Key="DialogCaptionTextStyle"
               TargetType="TextBlock"
               BasedOn="{StaticResource CaptionTextStyle}">
            <Setter Property="FontSize" Value="14.67" />
            <Setter Property="FontWeight" Value="SemiLight" />
            <Setter Property="Margin" Value="7 0 0 0" />
        </Style>
    </UserControl.Resources>

    <Border Background="{StaticResource ApplicationPageBackgroundBrush}"
            BorderBrush="{StaticResource ApplicationTextBrush}"
            BorderThickness="1">
        <StackPanel Margin="24">
            <TextBlock Text="XamlCruncher settings"
                       Style="{StaticResource SubheaderTextStyle}"
                       Margin="0 0 0 12" />

            <!-- Auto parsing -->
            <ToggleSwitch Header="Automatic parsing"
                          IsOn="{Binding AutoParsing, Mode=TwoWay}" />

            <!-- Orientation -->
            <TextBlock Text="Orientation"
                       Style="{StaticResource DialogCaptionTextStyle}" />

            <Grid Name="orientationRadioButtonGrid"
                  Margin="7 0 0 0">
```