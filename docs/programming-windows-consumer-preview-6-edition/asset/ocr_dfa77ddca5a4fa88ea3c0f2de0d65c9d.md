Simple: All classes referenced in XAML are allowed to have one (and only one) property that is designated as a “content” property. For this content property, and only this property, property-element tags are not required.

The content property for a particular class is specified as a .NET attribute. Somewhere in the actual class definition of the Panel class (from which Grid derives) is the following ContentProperty attribute:

```
[ContentProperty(Name="Children")]
public class Panel : FrameworkElement
{
    ...
}
```

What this means is simple. Whenever the XAML parser encounters some markup like this:

```
<Grid >
    <TextBlock ... />
    <TextBlock ... />
    <TextBlock ... />
</Grid>
```

then it checks the ContentProperty attribute of the Grid and discovers that these TextBlock elements should be added to the Children property.

Similarly, the definition of the UserControl class (from which Page derives) defines the Content property as its content property (which might sound appropriately redundant if you say it out loud):

```
[ContentProperty(Name="Content")]
public class UserControl : Control
{
    ...
}
```

You can define a ContentProperty attribute in your own classes. The ContentPropertyAttribute class required for this is in the Windows.UI.Xaml.Markup namespace.

Unfortunately, the current documentation for the Windows Runtime indicates only when a ContentProperty attribute has been set on a class—look in the Attributes section of the home page for the Panel class, for example—but not what that property actually is! You’ll just have to learn by example and retain by habit.

Fortunately, many content properties are defined to be the most convenient property of the class. For LinearGradientBrush, the content property is GradientStops. Although GradientStops is of type GradientStopCollection, XAML does not require collection objects to be explicitly included. Here’s the excessively wordy form of the LinearGradientBrush syntax:

```
<TextBlock Text="Hello, Windows 8!"
    FontSize="96">
    <TextBlock.Foreground>
        <LinearGradientBrush StartPoint="0 0" EndPoint="1 0">
            <LinearGradientBrush.GradientStops>
```