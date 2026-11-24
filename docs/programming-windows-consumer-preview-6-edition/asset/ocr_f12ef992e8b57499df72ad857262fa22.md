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