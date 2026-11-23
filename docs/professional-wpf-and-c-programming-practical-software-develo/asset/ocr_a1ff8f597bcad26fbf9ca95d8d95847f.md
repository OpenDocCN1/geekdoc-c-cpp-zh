```
Grid.Row="2" Height="23" HorizontalAlignment="Left" Margin="12,6,0,0"
Name="textBlock3" Text="Email" VerticalAlignment="Top" />
<TextBlock
Grid.Column="1" Grid.Row="2" Width="150" Height="23"
HorizontalAlignment="Left" Margin="11,4,0,0" Name="textBox3"
VerticalAlignment="Top" />
```

Run app again and you can see demo of four columns and four rows of Grid control which contains TextBlock and TextBox controls.

![](bbox=[0.16, 0.31, 0.875, 0.625])

In case of merging cells in Grid control, you can use the Grid.ColumnSpan or Grid.RowSpan properties.

> Note: Grid is the only layout panel that can distribute space in this manner.

Let's add last row and merge the first three columns into one column so, you will see the actual differences in the Grid control.

# ColumnSpan and RowSpan properties - XAML Code

```
<TextBlock
Grid.ColumnSpan="3" Grid.Row="3"
```