![](bbox=[0.285, 0.205, 0.7, 0.275])

The Margin property is defined by FrameworkElement, so it is available on every element. The property is of type Thickness (the same as the type of the BorderThickness property)—a structure with four properties named Left, Top, Right, and Bottom. Margin is exceptionally useful for defining a little breathing room around elements so that they don't butt up against each other, and it appears a lot in real-life XAML. Like BorderThickness, Margin can potentially have four different values. In XAML, they appear in the order left, top, right, and bottom. Specify just two values and the first applies to the left and right, and the second to the top and bottom.

In addition, Border defines a Padding property, which is similar to Margin except that it applies to the inside of the element rather than the outside. Try removing the Margin property from TextBlock and instead set Padding on the Border.

```
```xml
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
```

The result is the same. In either case, any HorizontalAlignment or VerticalAlignment settings on the TextBlock are now irrelevant.

For layout purposes, Margin is considered to be part of the size of the element, but otherwise it is entirely out of the element's control. The element cannot control the background color of its margin, for example. That color depends on the element's parent. Nor does an element get user input from the