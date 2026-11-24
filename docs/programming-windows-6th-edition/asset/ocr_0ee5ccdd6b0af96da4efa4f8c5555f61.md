TextBlock, the Grid doesn't change color like it did earlier. Instead, the TextBlock changes color! It's as if...yes, it's as if the TextBlock is now occupying the entire page and snagging all the Tapped events for itself.

And that's precisely the case. This TextBlock has default values of HorizontalAlignment and VerticalAlignment, but those default values are not Left and Top like the visuals may suggest. The default values are named Stretch, and that means that the TextBlock is stretched to the size of its parent, the Grid. It's hard to tell because the text still has a 48-pixel font, but the TextBlock has a transparent background that now fills the entire page.

In fact, throughout the Windows Runtime, all elements have default HorizontalAlignment and VerticalAlignment values of Stretch, and it's an important part of the Windows Runtime layout system. More details are coming in Chapter 4.

Let's put HorizontalAlignment and VerticalAlignment values in this TextBlock:

```
```xml
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBlock Text="Hello, Windows 8!"
               HorizontalAlignment="Left"
               VerticalAlignment="Top"
               Foreground="Red" />
</Grid>
```
```

Now the TextBlock is only occupying a small area in the upper-left corner of the page, and when you tap outside the TextBlock, the Grid changes color.

Now change HorizontalAlignment to TextAlignment:

```
```xml
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBlock Text="Hello, Windows 8!"
               TextAlignment="Left"
               VerticalAlignment="Top"
               Foreground="Red" />
</Grid>
```
```

The program looks the same. The text is still positioned at the upper-left corner. But now when you tap to the right of the TextBlock, the TextBlock changes color rather than the Grid. The TextBlock has its default HorizontalAlignment property of Stretch, so it is now occupying the entire width of the screen, but within the total width that the TextBlock occupies, the text is aligned to the left.

The lesson: HorizontalAlignment and TextAlignment are not equivalent, although they might seem to be if you judge solely from the visuals.

Now try another experiment by restoring the HorizontalAlignment setting and removing the Background property of the Grid:

```
```xml
<Grid>
    <TextBlock Text="Hello, Windows 8!"
               HorizontalAlignment="Left"
               VerticalAlignment="Top"
               Foreground="Red" />
</Grid>
```
```