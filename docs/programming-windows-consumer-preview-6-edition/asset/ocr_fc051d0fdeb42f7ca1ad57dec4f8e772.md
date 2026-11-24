```
```xml
<GradientStopCollection>
    <GradientStop Offset="0" Color="Blue" />
    <GradientStop Offset="1" Color="Red" />
</LinearGradientBrush.GradientStops>
</LinearGradientBrush>
</TextBlock.Foreground>
</TextBlock>
```
```

Neither the LinearGradientBrush.GradientStops property elements nor the GradientStopCollection tags are required, so it simplifies to this:

```
```xml
<TextBlock Name="txtBlk" Text="Hello, Windows 8!"
    FontSize="96">
    <TextBlock.Foreground>
        <LinearGradientBrush StartPoint="0 0" EndPoint="1 0">
            <GradientStop Offset="0" Color="Blue" />
            <GradientStop Offset="1" Color="Red" />
        </LinearGradientBrush>
    </TextBlock.Foreground>
</TextBlock>
```
```

Now it's difficult to imagine how it can get any simpler and still be valid XML.

It is now possible to rewrite the GradientBrushCode program so that everything is done in XAML:

Project: GradientBrushMarkup | File: BlankPage.xaml (excerpt)

```
```xml
<Grid>
    <Grid.Background>
        <LinearGradientBrush StartPoint="0 0" EndPoint="1 0">
            <GradientStop Offset="0" Color="Red" />
            <GradientStop Offset="1" Color="Blue" />
        </LinearGradientBrush>
    </Grid.Background>
    <TextBlock Name="txtBlk"
        Text="Hello, Windows 8!"
        FontSize="96"
        FontWeight="Bold"
        HorizontalAlignment="Center"
        VerticalAlignment="Center">
        <TextBlock.Foreground>
            <LinearGradientBrush StartPoint="0 0" EndPoint="1 0">
                <GradientStop Offset="0" Color="Blue" />
                <GradientStop Offset="1" Color="Red" />
            </LinearGradientBrush>
        </TextBlock.Foreground>
    </TextBlock>
</Grid>
```
```

Even with the property element syntax, it's more readable than the code version. What code illustrates most clearly is how something is built. Markup shows the completed construction.

Here's something to watch out for—suppose you define a property element on a Grid with multiple