
VerticalAlignment.Stretch. These default Stretch settings imply parent-driven layout: elements automatically stretch to become as large as their parents. This is not always visually apparent, but in the last chapter you saw how a TextBlock stretched to the size of its parent gets all the Tapped events anywhere within that parent.

When the HorizontalAlignment or VerticalAlignment properties are set to values other than Stretch, the element sets its own width or height based on its content and layout becomes more child-driven.

The important role of HorizontalAlignment and VerticalAlignment also becomes apparent when you start adding more parents and children to the page. For example, suppose you want to display a TextBlock with a border around it. You might discover (perhaps with some dismay) that the TextBlock has no properties that relate to a border. However, the Windows.UI.Xaml.Controls namespace contains a Border element with a property named Child. So you put the TextBlock in a Border and put the Border in the Grid, like so:

```
Project: NaiveBorderedText | File: BlankPage.xaml (excerpt)
<Page >
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<Border BorderBrush="Red"
BorderThickness="12"
CornerRadius="24"
Background="Yellow">
<TextBlock Text="Hello Windows 8!"
FontSize="96"
Foreground="Blue"
HorizontalAlignment="Center"
VerticalAlignment="Center" />
</Border>
</Grid>
</Page>
```

The BorderThickness property defined by Border can be set to different values for the four sides. Just specify four different values in the order left, top, right, and bottom. If you specify only two values, the first applies to the left and right and the second applies to the top and bottom. The CornerRadius property defines the curvature of the corners. You can set it a uniform value or four different values in the order upper-left, upper-right, lower-right, and lower-left.

Notice the HorizontalAlignment and VerticalAlignment properties set on the TextBlock. The markup looks reasonable, but the result is probably not what you want:

![](img/6954614f8f991964a7238f0df4510617_107_0.png)

Because Border derives from FrameworkElement, it also has HorizontalAlignment and VerticalAlignment properties, and their default values are Stretch, which causes the size of the Border to be stretched to the size of its parent. To get the effect you probably want, you need to move the HorizontalAlignment and VerticalAlignment settings from the TextBlock to the Border.

```xml
Project: BetterBorderedText File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Border BorderBrush="Red"
            BorderThickness="12"
            CornerRadius="24"
            Background="Yellow"
            HorizontalAlignment="Center"
            VerticalAlignment="Center">
        <TextBlock Text="Hello Windows 8!"
                   FontSize="96"
                   Foreground="Blue"
                   Margin="24" />
    </Border>
</Grid>
```

I've also added a quarter-inch margin to the TextBlock by setting its Margin property. This causes the Border to be a quarter-inch larger than the size of the text on all four sides:

![](img/6954614f8f991964a7238f0df4510617_108_0.png)

The Margin property is defined by FrameworkElement, so it is available on every element. The property is of type Thickness (the same as the type of the BorderThickness property)—a structure with four properties named Left, Top, Right, and Bottom. Margin is exceptionally useful for defining a little breathing room around elements so that they don't butt up against each other, and it appears a lot in real-life XAML. Like BorderThickness, Margin can potentially have four different values. In XAML, they appear in the order left, top, right, and bottom. Specify just two values and the first applies to the left and right, and the second to the top and bottom.

In addition, Border defines a Padding property, which is similar to Margin except that it applies to the inside of the element rather than the outside. Try removing the Margin property from TextBlock and instead set Padding on the Border.

```
<Border BorderBrush="Red"
        BorderThickness="12"
        CornerRadius="24"
        Background="Yellow"
        HorizontalAlignment="Center"
        VerticalAlignment="Center"
        Padding="24">
    <TextBlock Text="Hello Windows 8!"
               FontSize="96"
               Foreground="Blue" />
</Border>
```

The result is the same. In either case, any HorizontalAlignment or VerticalAlignment settings on the TextBlock are now irrelevant.

For layout purposes, Margin is considered to be part of the size of the element, but otherwise it is entirely out of the element's control. The element cannot control the background color of its margin, for example. That color depends on the element's parent. Nor does an element get user input from the margin area. If you tap in an element's margin area, the element's parent gets the Tapped event.

The Padding property is also of type Thickness, but only a few classes define a Padding property: Control, Border, TextBlock, RichTextBlock, and RichTextBlockOverflow. The Padding property defines an area inside the element. This area is considered to be part of the element for all purposes, including user input.

If you want a TextBlock to respond to taps not only on the text itself but also within a 100-pixel area surrounding the text, set the Padding property of the TextBlock to 100 rather than the Margin property.

## Rectangle and Ellipse

As you saw in Chapter 2, “XAML Syntax,” the Windows.UI.Xaml.Shapes namespace contains classes used to render vector graphics: lines, and curves, and filled areas. The Shape class itself derives from FrameworkElement and defines various properties, including Stroke (for specifying the brush used to render straight lines and curves), StrokeThickness, and Fill (for specifying the brush used to render enclosed areas).

Six classes derive from Shape. Line, Polyline, and Polygon render straight lines based on coordinate points, and Path uses a series of classes in Windows.UI.Xaml.Media for rendering a series of straight lines, arcs, and Bezier curves.

The remaining two classes that derive from Shape are Rectangle and Ellipse. Despite the innocent names, these elements are real oddities in that they define figures without the use of coordinate points. Here, for example, is a tiny piece of XAML to render an ellipse:

```
Project: SimpleEllipse | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Ellipse Stroke="Red"
        StrokeThickness="24"
        Fill="Blue" />
</Grid>
```

Notice how the ellipse fills its container:

![](img/6954614f8f991964a7238f0df4510617_110_0.png)

Like all other FrameworkElement derivatives, Ellipse has default HorizontalAlignment and VerticalAlignment settings of Stretch, but Ellipse most decisively reveals the implications of these settings.

What happens if you set a nondefault HorizontalAlignment or VerticalAlignment on this Ellipse element? Try it! The ellipse shrinks down to nothing. It disappears. In fact, it’s hard to imagine how it can legitimately have any other behavior. If you do not want the Ellipse or Rectangle element to fill its container, your only real alternative is to set explicit Height and Width values on it.

The Shape class also defines a Stretch property, which is similar to the Stretch property defined by Image. For example, in the SimpleEllipse program, if you set the Stretch property to Uniform, you’ll get a special case of ellipse that has equal horizontal and vertical radii. This is a circle, and its diameter is set to the minimum of the container’s width and height. Setting the Stretch property to UniformToFill also gets you a circle, but now the diameter is the maximum of the container’s width and height, so part of the circle is cropped:
