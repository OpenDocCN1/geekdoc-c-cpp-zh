![](bbox=[0.126, 0.086, 0.793, 0.39])

# # Horizontal Stacks

It is also possible to use `StackPanel` to stack elements horizontally by setting its `Orientation` property to `Horizontal`. The `SimpleHorizontalStack` program shows an example:

```
Project: SimpleHorizontalStack | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <StackPanel Orientation="Horizontal"
        VerticalAlignment="Center"
        HorizontalAlignment="Center">
        <TextBlock Text="Rectangle: "
            VerticalAlignment="Center" />
        <Rectangle Stroke="Blue"
            Fill="Red"
            Width="72"
            Height="72"
            Margin="12 0"
            VerticalAlignment="Center" />
        <TextBlock Text="Ellipse: "
            VerticalAlignment="Center" />
        <Ellipse Stroke="Red"
            Fill="Blue"
            Width="72"
            Height="72"
            Margin="12 0"
```