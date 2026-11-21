```
</Grid.ColumnDefinitions>
<Grid.RowDefinitions>
<RowDefinition Height="15" />
<RowDefinition Height="Auto" />
<!-- Date -->
<RowDefinition Height="Auto" />
<!-- Sub Total -->
<RowDefinition Height="Auto" />
<!-- Tip -->
<RowDefinition />
<!-- Tip -->
<RowDefinition Height="Auto" />
<!-- Parties -->
<RowDefinition />
<!-- Parties -->
<RowDefinition />
<!-- Final totals -->
</Grid.RowDefinitions>

<StackPanel Grid.Row="0"
Margin="12,17,0,28">
<TextBlock Text="SPLIT THE TAB"
Style="{StaticResource
TitleTextBlockStyle}" />
</StackPanel>

<!-- Date -->
<DatePicker x:Name="DatePickerMeal"
Header="Date:"
Grid.Column="0"
Grid.ColumnSpan="3"
Grid.Row="1"
VerticalAlignment="Center"
Foreground="Black"
BorderBrush="Black"
Date="{Binding Date,
Converter={StaticResource
DateTimeToDateTimeOffsetConver
Mode=TwoWay}"/>

<!-- Sub Total -->
<TextBlock Text="Total:"
Grid.Row="2"
Grid.Column="0"
Style="{StaticResource
TitleTextBlockStyle}"
VerticalAlignment="Center"
Foreground="Black" />
<TextBox x:Name="TextBoxTotal"
Grid.Column="1"
Grid.Row="2"
VerticalAlignment="Center"
Text="{Binding SubTotal}"
Foreground="Black" />
<TextBlock Grid.Row="3"
```