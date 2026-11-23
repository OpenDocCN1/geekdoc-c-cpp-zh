To create custom control template for first you have shown XAML for Button control as flowing example.

# Button control - XAML Code

```
<Button
    x:Name="buttonSave" Width="80"
    HorizontalContentAlignment="Center"
    HorizontalAlignment="Center"
    Height="26" Content="Save" />
```

Now, you can customize the appearance of a Button by using Button.Template as below example.

# ControlTemplate UIElement - XAML Code

```
<Button
    x:Name="buttonSave" Width="80"
    HorizontalContentAlignment="Center"
    HorizontalAlignment="Center"
    Height="26" Content="Save">
    <Button.Template>
        <ControlTemplate>
            <Rectangle RadiusX="10" Fill="Orange"
                Stroke="Black" RadiusY="10"/>
        </ControlTemplate>
    </Button.Template>
</Button>
```

The ControlTemplate UIElement enables you to change look and feel on controls. Here's what it looks like.