```
HorizontalAlignment="Center"
VerticalAlignment="Center" />
</Grid>
</ControlTemplate>
</Button.Template>
</Button>
```

The ControlTemplate UIElement and TextBlock control enables you to replace text on controls. Here's what it looks like.

![](bbox=[0.16, 0.33, 0.87, 0.64])

# 2.6.1. ContentControl UIElement

Additional, by using ContentControl UIElement to replace content on Button control instead of using TextBlock control as follows.

# ContentControl UIElement - XAML Code

```
<Button>
x:Name="buttonDelete"
Width="80" Height="26"
HorizontalContentAlignment="Center"
```