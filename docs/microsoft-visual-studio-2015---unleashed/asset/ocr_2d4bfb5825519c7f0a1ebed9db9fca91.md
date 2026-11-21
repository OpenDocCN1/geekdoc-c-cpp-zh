```
```xml
<!-- Sub Total -->
<TextBlock Text="Total:"
    Grid.Row="2"
    Grid.Column="0"
    Style="{StaticResource TitleTextBlockStyle}"
    VerticalAlignment="Center"
    Foreground="Black" />
<TextBox x:Name="TextBoxTotal"
    Grid.Column="1"
    Grid.Row="2"
    VerticalAlignment="Center"
    Text="{Binding SubTotal}"
    Foreground="Black" />

<TextBlock Grid.Row="3"
    Style="{StaticResource BodyTextBlockStyle}"
    Text="Tip:"
    Margin="0,15,0,0"
    Foreground="Black" />
```
```