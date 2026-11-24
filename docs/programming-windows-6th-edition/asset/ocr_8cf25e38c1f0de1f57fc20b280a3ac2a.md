```
<Grid Grid.Row="0"
      Grid.Column="0">
...
</Grid>
<!-- Result -->
<Rectangle Name="rectangleResult"
           Grid.Column="1"
           Grid.Row="0">
<Rectangle.Fill>
<SolidColorBrush x:Name="brushResult"
                 Color="Black" />
</Rectangle.Fill>
</Rectangle>
</Grid>
```

The outer Grid has its RowDefinitions and ColumnDefinitions collections initialized for either contiguity: two columns or two rows. In each collection, the second item has been given a name so that it can be accessed from code. The second row has a height of zero, so the initial configuration assumes a landscape mode.

The inner Grid (containing the TextBlock elements and Slider controls) is always in either the first column or first row:

```
<Grid Grid.Row="0"
      Grid.Column="0">
...
</Grid>
```

Setting Grid.Row and Grid.Column attributes on a Grid always looks a little peculiar to me. They refer not to the rows and columns of this Grid but to the rows and columns of the parent Grid. The default values of these attached properties are both zero, so these particular attribute settings aren't actually required.

The Rectangle is initially in the second column and first row:

```
<Rectangle Name="rectangleResult"
           Grid.Column="1"
           Grid.Row="0">
...
</Rectangle>
```

In this version of the program the Rectangle has a name, so these attached properties can be changed from the code-behind file. This is done in the SizeChanged event handler set on the outer Grid: