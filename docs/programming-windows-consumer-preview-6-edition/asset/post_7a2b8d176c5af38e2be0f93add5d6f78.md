
from UserControl:

```
<UserControl
  x:Class="DependencyPropertiesWithBindings.GradientButton"  >
</UserControl>
```

Change that to Button as well:

```
<Button
  x:Class="DependencyPropertiesWithBindings.GradientButton"  >
  ...
</Button>
```

Normally when you put stuff between the root tags of a XAML file, you're implicitly setting the Content property. But in this case we don't want to set the Content property of the Button. We want to set the Foreground property of GradientButton to a LinearGradientBrush. This requires property-element tags of Button.Foreground. Here's the complete XAML file:

Project: DependencyPropertiesWithBindings | File: GradientButton.xaml

```
<Button
  x:Class="DependencyPropertiesWithBindings.GradientButton"
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
  Name="root">
  <Button.Foreground>
    <LinearGradientBrush>
      <GradientStop Offset="0"
        Color="{Binding ElementName=root,
        Path=Color1}" />
      <GradientStop Offset="1"
        Color="{Binding ElementName=root,
        Path=Color2}" />
    </LinearGradientBrush>
  </Button.Foreground>
</Button>
```

Notice the cool way that the Color properties of the GradientStop objects are set: the root element is given a name of "root" so that it can be the source of two data bindings referencing the custom dependency properties.

The BlankPage.xaml file for this project is the same as the previous project, and the result is also the same.

## RadioButton Tags

A group of RadioButton controls allows a user to choose between one of several mutually exclusive items. From the program's perspective, often it is convenient that each RadioButton in a particular group corresponds with a member of an enumeration and that the enumeration value be identifiable from the RadioButton object. This allows all the buttons in a group to share the same event handler.

The Tag property is ideal for this purpose. For example, suppose you want to write a program that lets you experiment with the StrokeStartLineCap, StrokeEndLineCap, and StrokeLineJoin properties defined by the Shape class. When rendering thick lines, these properties govern the shape of the ends of the line and the shape where two lines join. The first two properties are set to members of the PenLineCap enumeration type and the third is set to members of the PenLineJoin enumeration.

For example, one of the members of the PenLineJoin enumeration is Bevel. You might define a RadioButton to represent this option like so:

```
<RadioButton Content="Bevel Join"
 Tag="Bevel"
 ... />
```

The problem is that “Bevel” is interpreted by the XAML parser as a string, so in the event handler in the code-behind file, you need to use switch and case to differentiate between the different strings or Enum.TryParse to convert the string into an actual PenLineJoin.Bevel value.

A better way of defining the Tag property involves breaking it out as a property element and explicitly indicating that it’s being set to a value of type PenLineJoin:

```
<RadioButton Content="Bevel Join">
    <RadioButton.Tag>
        <PenLineJoin>Bevel</PenLineJoin>
    </RadioButton.Tag>
</RadioButton>
```

Of course, this is a bit cumbersome. Nevertheless, I’ve used this approach in the LineCapsAndJoins project. The XAML file defines three groups of RadioButton controls for the three Shape properties. Each group contains three or four controls corresponding to the appropriate enumeration members.

Project: LineCapsAndJoins | File: Page.xaml (excerpt)

```
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Grid.RowDefinitions>
        <RowDefinition Height="*" />
        <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="Auto" />
        <ColumnDefinition Width="*" />
        <ColumnDefinition Width="Auto" />
    </Grid.ColumnDefinitions>
    <StackPanel Name="startLineCapPanel"
        Grid.Row="0" Grid.Column="0"
        Margin="24">
    <RadioButton Content="Flat start"
             Checked="OnStartLineCapRadioButtonChecked">
    <RadioButton.Tag>
        <PenLineCap>Flat</PenLineCap>
    </RadioButton.Tag>
</RadioButton>
<RadioButton Content="Round start"
             Checked="OnStartLineCapRadioButtonChecked">
    <RadioButton.Tag>
        <PenLineCap>Round</PenLineCap>
    </RadioButton.Tag>
</RadioButton>
<RadioButton Content="Square start"
             Checked="OnStartLineCapRadioButtonChecked">
    <RadioButton.Tag>
        <PenLineCap>Square</PenLineCap>
    </RadioButton.Tag>
</RadioButton>
<RadioButton Content="Triangle start"
             Checked="OnStartLineCapRadioButtonChecked">
    <RadioButton.Tag>
        <PenLineCap>Triangle</PenLineCap>
    </RadioButton.Tag>
</RadioButton>
</StackPanel>

<StackPanel Name="endLineCapPanel"
            Grid.Row="0" Grid.Column="2"
            Margin="24">
    <RadioButton Content="Flat end"
                 Checked="OnEndLineCapRadioButtonChecked">
        <RadioButton.Tag>
            <PenLineCap>Flat</PenLineCap>
        </RadioButton.Tag>
    </RadioButton>
    <RadioButton Content="Round end"
                 Checked="OnEndLineCapRadioButtonChecked">
        <RadioButton.Tag>
            <PenLineCap>Round</PenLineCap>
        </RadioButton.Tag>
    </RadioButton>
    <RadioButton Content="Square end"
                 Checked="OnEndLineCapRadioButtonChecked">
        <RadioButton.Tag>
            <PenLineCap>Square</PenLineCap>
    </RadioButton.Tag>
</RadioButton>
<RadioButton Content="Triangle End">
    <RadioButton.Tag>
        <PenLineCap>Triangle</PenLineCap>
    </RadioButton.Tag>
</RadioButton>
</StackPanel>
<StackPanel Name="lineJoinPanel"
    Grid.Row="1" Grid.Column="1"
    HorizontalAlignment="Center"
    Margin="24">
    <RadioButton Content="Bevel join"
        Checked="OnLineJoinRadioButtonChecked">
        <RadioButton.Tag>
            <PenLineJoin>Bevel</PenLineJoin>
        </RadioButton.Tag>
    </RadioButton>
    <RadioButton Content="Miter join"
        Checked="OnLineJoinRadioButtonChecked">
        <RadioButton.Tag>
            <PenLineJoin>Miter</PenLineJoin>
        </RadioButton.Tag>
    </RadioButton>
    <RadioButton Content="Round join"
        Checked="OnLineJoinRadioButtonChecked">
        <RadioButton.Tag>
            <PenLineJoin>Round</PenLineJoin>
        </RadioButton.Tag>
    </RadioButton>
</StackPanel>
<Polyline Name="polyline"
    Grid.Row="0"
    Grid.Column="1"
    Points="0 0, 500 0, 1000 0"
    Stroke="{StaticResource ApplicationTextBrush}"
    StrokeThickness="100"
    Margin="24" />
</Grid>
```

Each of the three groups of RadioButton controls is in its own StackPanel, and all the controls within each StackPanel share the same handler for the Checked event.

The markup doesn't put any RadioButton in its checked state. This is the responsibility of the constructor in the code-behind file. At the bottom of the markup is a thick Polyline waiting for its StrokeStartLineCap, StrokeEndLineCap, and StrokeLineJoin properties to be set. This happens in the three Checked event handlers also in the code-behind file:

```
public sealed partial class BlankPage : Page
{
    public BlankPage()
    {
        this.InitializeComponent();

        foreach (UIElement child in startLineCapPanel.Children)
        {
            (child as RadioButton).IsChecked =
                (PenLineCap)(child as RadioButton).Tag == polyline.StrokeStartLineCap;
        }

        foreach (UIElement child in endLineCapPanel.Children)
        {
            (child as RadioButton).IsChecked =
                (PenLineCap)(child as RadioButton).Tag == polyline.StrokeEndLineCap;
        }

        foreach (UIElement child in lineJoinPanel.Children)
        {
            (child as RadioButton).IsChecked =
                (PenLineJoin)(child as RadioButton).Tag == polyline.StrokeLineJoin;
        }
    }

    void OnStartLineCapRadioButtonChecked(object sender, RoutedEventArgs args)
    {
        polyline.StrokeStartLineCap = (PenLineCap)(sender as RadioButton).Tag;
    }

    void OnEndLineCapRadioButtonChecked(object sender, RoutedEventArgs args)
    {
        polyline.StrokeEndLineCap = (PenLineCap)(sender as RadioButton).Tag;
    }

    void OnLineJoinRadioButtonChecked(object sender, RoutedEventArgs args)
    {
        polyline.StrokeLineJoin = (PenLineJoin)(sender as RadioButton).Tag;
    }
}
```

The constructor loops through all the RadioButton controls in each group, setting the IsChecked property to true if the Tag value matches the corresponding property of the Polyline. Any further RadioButton checking occurs under the user's control. The event handlers simply need to set a property of the Polyline based on the Tag property of the checked RadioButton. Here's the result:
