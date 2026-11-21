```
<ListBox Grid.Row="1"
    HorizontalAlignment="Stretch"
    Margin="5" Name="listBox1"
    VerticalAlignment="Stretch"
    Width="175"
    ItemsSource="{Binding}"
    ItemTemplate="{StaticResource ImageDataTemplate}"
    SelectionChanged="listBox1_SelectionChanged" />
<Menu Grid.ColumnSpan="2"
    Background="{DynamicResource MenuBackgroundGradientBrush}"
    HorizontalAlignment="Stretch"
    Margin="0"
    Name="menu1"
    VerticalAlignment="Stretch">
    <MenuItem Header="_Folder"
        VerticalAlignment="Center">
        <MenuItem x:Name="OpenMenuItem"
            Header="_Open"
            Click="FolderOpenMenuItem_Click"
            VerticalAlignment="Center">
        </MenuItem>
    </MenuItem>
</Menu>
<Grid Grid.Row="1" Grid.Column="1">
    <Grid.RowDefinitions>
        <RowDefinition Height="**" />
        <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>
```