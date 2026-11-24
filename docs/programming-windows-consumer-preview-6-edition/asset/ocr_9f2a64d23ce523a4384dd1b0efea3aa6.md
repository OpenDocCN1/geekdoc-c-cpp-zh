You cannot derive a style from an implicit style. However, an implicit style can be based on a nonimplicit style. Simply provide TargetType and BasedOn attributes and leave out the x:Key.

The implicit style is very powerful, but remember: With great power comes...and you know the rest. In a large application, styles can be defined all over the place and visual trees can extend over multiple XAML files. It sometimes happens that a style is implicitly applied to an element, but it’s very hard to determine where that style is actually defined!

At this point, you can begin using (or at least start looking at) the TextBlock styles defined in the StandardStyles.xaml file. These are called BasicTextStyle, BaselineTextStyle, HeaderTextStyle, SubheaderTextStyle, TitleTextStyle, ItemTextStyle, BodyTextStyle, and CaptionTextStyle, and obviously they are for more extensive text layout than I’ve been doing here.

# A Taste of Data Binding

Another way to share objects in a XAML file is through data bindings. Basically, a data binding establishes a connection between two properties of different objects. As you’ll see in Chapter 6, “WinRT and MVVM,” data bindings find their greatest application in linking visual elements on a page with data sources, and they form a crucial part of implementing the popular Model-View-View Model (MVVM) architectural pattern. In MVVM, the target of the binding is a visual element in the View, and the source of the binding is a property in a corresponding View Model.

You can also use data bindings to link properties of two elements. Like StaticResource, Binding is generally expressed as a markup extension, which means that it appears between a pair of curly braces. However, Binding is more elaborate than StaticResource and can alternatively be expressed in property-element syntax.

Here’s the Resources section from the SharedBrushWithBinding project:

```
<Page.Resources>
    <x:String x:Key="appName">Shared Brush with Binding</x:String>

    <Style TargetType="TextBlock">
        <Setter Property="FontFamily" Value="Times New Roman" />
        <Setter Property="FontSize" Value="96" />
    </Style>
</Page.Resources>
```

The implicit style for the TextBlock no longer has a Foreground property. The LinearGradientBrush is defined on the first of the four TextBlock elements that use that brush, and the subsequent TextBlock elements reference that same brush through a binding:

```
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBlock Text="{StaticResource appName}">
```