```
<LinearGradientBrush x:Key="rainbowBrush">
    <GradientStop Offset="0" Color="Red" />
    <GradientStop Offset="0.17" Color="Orange" />
    <GradientStop Offset="0.33" Color="Yellow" />
    <GradientStop Offset="0.5" Color="Green" />
    <GradientStop Offset="0.67" Color="Blue" />
    <GradientStop Offset="0.83" Color="Indigo" />
    <GradientStop Offset="1" Color="Violet" />
</LinearGradientBrush>
<FontFamily x:Key="fontFamily">Times New Roman</FontFamily>
<x:Double x:Key="fontSize">96</x:Double>
</Page.Resources>
</Page>
```

Often the definition of resources near the top of a XAML file is referred to as a ‘resources section.’ This particular Resources dictionary is initialized with four items of four different types: String, LinearGradientBrush, FontFamily, and Double. Notice the ‘x’ prefix on String and Double. These are .NET primitive types, of course, but they are not Windows Runtime types, and hence they are not in the default XAML namespace. The x:Boolean and x:Int32 types are also available.

Also notice that each of these objects has an x:Key attribute. The x:Key attribute is valid only in a Resources dictionary. As the name suggests, the x:Key attribute is the key for that item in the dictionary.

In the body of the XAML file, an element references the resource by using this key in some special markup called a XAML markup extension.

There are just a few XAML markup extensions, and you’ll always recognize them by curly braces. The markup extension for referencing a resource consists of the keyword StaticResource and the key name. In fact, you’ll already seen the StaticResource markup extension numerous times: it provides the standard Grid with a background brush. The rest of this XAML file uses StaticResource to obtain items defined in the Resources dictionary:

Project: SharedBrush | File: BlankPage.xaml (excerpt)

```
<Page >
...
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<TextBlock Text="{StaticResource appName}"
FontSize="48"
HorizontalAlignment="Center"
VerticalAlignment="Center" />
<TextBlock Text="Top Text"
Foreground="{StaticResource rainbowBrush}"
FontFamily="{StaticResource fontFamily}"
FontSize="{StaticResource fontSize}"
HorizontalAlignment="Center" />
VerticalAlignment="Top" />
```