```
```xml
<Grid.RowDefinitions>
    <RowDefinition Height="Auto" />
    <RowDefinition Height="Auto" />
</Grid.RowDefinitions>
<Grid.ColumnDefinitions>
    <ColumnDefinition Width="Auto" />
    <ColumnDefinition Width="Auto" />
</Grid.ColumnDefinitions>
<Grid.Resources>
    <Style TargetType="Border">
        <Setter Property="BorderBrush"
        Value="{StaticResource ApplicationTextBrush}" />
        <Setter Property="BorderThickness" Value="1" />
        <Setter Property="Padding" Value="3" />
    </Style>
    <Style TargetType="TextBlock">
        <Setter Property="TextAlignment" Value="Center" />
    </Style>
    <Style TargetType="local:EditOrientationRadioButton">
        <Setter Property="Margin" Value="0 6 12 6" />
    </Style>
</Grid.Resources>
<local:EditOrientationRadioButton Grid.Row="0" Grid.Column="0"
    EditOrientationTag="Left"
    Checked="OnOrientationRadioButtonChecked">
    <StackPanel Orientation="Horizontal">
        <Border>
            <TextBlock Text="edit" />
        </Border>
        <Border>
            <TextBlock Text="display" />
        </Border>
    </StackPanel>
</local:EditOrientationRadioButton>
<local:EditOrientationRadioButton Grid.Row="0" Grid.Column="1"
    EditOrientationTag="Bottom"
    Checked="OnOrientationRadioButtonChecked">
    <StackPanel>
        <Border>
            <TextBlock Text="display" />
        </Border>
        <Border>
            <TextBlock Text="edit" />
        </Border>
    </StackPanel>
</local:EditOrientationRadioButton>
<local:EditOrientationRadioButton Grid.Row="1" Grid.Column="0"
```