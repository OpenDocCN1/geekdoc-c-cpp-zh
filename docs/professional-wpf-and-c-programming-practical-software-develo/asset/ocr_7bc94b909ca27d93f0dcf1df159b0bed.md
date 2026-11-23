# Window.Resources Button - XAML Code

```
<Button
    x:Name="buttonSave"
    Template="{DynamicResource XButtonTemplate}"
    Width="80" Height="26" Content="Save"
    HorizontalContentAlignment="Center"
    HorizontalAlignment="Center"
    Click="buttonSave_Click">
    </Button>
    <TextBlock Text="" />
    <Button x:Name="buttonDelete"
    Template="{DynamicResource XButtonTemplate}"
    Width="80" Height="26"
    Content="Delete"
    HorizontalContentAlignment="Center"
    HorizontalAlignment="Center"
    Click="buttonDelete_Click">
</Button>
```

In this example, there are two button controls which inherits from same resource. as shown a follows.