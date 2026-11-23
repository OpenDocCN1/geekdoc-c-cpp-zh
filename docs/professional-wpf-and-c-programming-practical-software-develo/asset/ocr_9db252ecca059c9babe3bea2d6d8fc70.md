```
<local:TitleTextBlock
    x:Name = "TitleTextBlock"
    Text = "Hellow World"
    Width="Auto" Height="25"
    Grid.Column="0" Grid.Row="0" />
<Button
    x:Name = "button" Height="25"
    Content="Button" Click="button_Click"
    Grid.Column="1" Grid.Row="0"
    Margin="10,0,10,10" />
</Grid>
```

To set text while press button you continue to create the button_Click method for Button, and here is example looks like.

# button_Click - C# Code

```
void button_Click (object sender, RoutedEventArgs e)
{
    //Assign text to SetText property via Dependency Property
    TitleTextBlock.SetText
    = "Hellow DependencyProperty World";
}
```

Below is a screenshot of how call the SetText dependency property looks like.

![](bbox=[0.3, 0.72, 0.72, 0.88])