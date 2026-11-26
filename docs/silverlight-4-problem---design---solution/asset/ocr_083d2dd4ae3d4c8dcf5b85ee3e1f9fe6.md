```
</ItemsPanelTemplate>
</ListBox.ItemsPanel>
<ListBox.ItemContainerStyle>
<Style TargetType="ListBoxItem">
<Setter Property="Template">
<ControlTemplate TargetType="ListBoxItem">
<ControlTemplate.Triggers>
<Trigger Property="IsSelected" Value="True">
<Setter Property="Background" Value="{Binding Path=.}" />
</Setter>
</ControlTemplate.Triggers>
</ControlTemplate>
</Setter>
</Style>
</ListBox.ItemContainerStyle>
</ListBox>
```

# Code snippet MeasurementSummary.xaml

The custom ListBox takes care of displaying all of the standard measurement values. In case you are wondering how the ListBox will actually display the standard measurements, notice how the ItemsSource property of the ListBox is set to values. Just as you did for the previous summary controls, you'll create a custom business object to hold the measurement values along with the URL to the most recently uploaded image called DailyMeasurementSummary. In this object, you'll have a list of string values that will contain a formatted string containing the measurement name and the current value. The only thing left for the user interface is the Image control that will display the most recently uploaded image of the user. The XAML code required for this is almost as pretty simple and only requires a StackPanel along with the Border, Image, and a TextBlock, as shown in the following code. As far as the Source property of the Image control, that will be taken care of soon enough in the code behind. With this XAML completed, you are pretty much finished with the user interface.

![](bbox=[0.08, 0.6, 0.16, 0.68])

```
<Style x:Key="MeasurementSummaryStackPanelStyle" TargetType="StackPanel">
<Setter Property="HorizontalAlignment" Value="Right" />
<Setter Property="Margin" Value="0,10,0,5" />
</Style>
<Style x:Key="MeasurementSummaryImageBorderStyle" TargetType="Border">
<Setter Property="BorderBrush" Value="#FF000000" />
<Setter Property="Background" Value="#FFFFFFF" />
<Setter Property="BorderThickness" Value="1" />
<Setter Property="Width" Value="175" />
<Setter Property="Height" Value="200" />
<Setter Property="Margin" Value="0,10,0,0" />
</Style>
<Style x:Key="MeasurementSummaryImageStyle" TargetType="Image">
<Setter Property="Stretch" Value="Fill" />
</Style>
<Style x:Key="MeasurementSummaryImageTextStyle" TargetType="TextBlock">
<Setter Property="Margin" Value="0,10,0,0" />
<Setter Property="HorizontalAlignment" Value="Center" />
</Style>
<StackPanel Grid.Column="1" Style="{StaticResource
```