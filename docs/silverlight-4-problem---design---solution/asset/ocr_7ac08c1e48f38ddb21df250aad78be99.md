and the third row the Legend. The following XAML code shows the custom Chart template that you will use for both the FoodSummary control and the ExerciseSummary control charts.

```
xmlns:charting.visuals="clr-namespace:System.Windows.Controls.DataVisualization;assembly=System.Windows.Controls.DataVisualization.Toolkit"
xmlns:charting.primitives="clr-namespace:System.Windows.Controls.DataVisualization.Charting.Primitives;assembly=System.Windows.Controls.DataVisualization.Toolkit"
<Style x:Key="FoodSummaryChartStyle" TargetType="charting:Chart">
<Setter Property="BorderThickness" Value="0" />
<Setter Property="Width" Value="150" />
<Setter Property="VerticalAlignment" Value="Top" />
<Setter Property="HorizontalAlignment" Value="Right" />
<Setter Property="Template">
<Setter.Value>
<ControlTemplate TargetType="charting:Chart">
<Border Background="{TemplateBinding Background}" BorderBrush="{TemplateBinding BorderBrush}" BorderThickness="{TemplateBinding BorderThickness}" Padding="{TemplateBinding Padding}">
<Grid>
<Grid.RowDefinitions>
<RowDefinition Height="Auto" />
<RowDefinition Height="*" />
<RowDefinition Height="Auto" />
</Grid.RowDefinitions>
<Grid.ColumnDefinitions>
<ColumnDefinition Width="*" />
<ColumnDefinition Width="Auto" />
</Grid.ColumnDefinitions>
<chartingprimitives:EdgePanel x:Name="ChartArea"*
Style="{TemplateBinding ChartAreaStyle}" />
Title="{TemplateBinding LegendTitle}" Style="{StaticResource SummaryChartLegendStyle}" Margin="0,5,0,0" Grid.Row="2" />
</ControlTemplate>
</Setter.Value>
</Setter>
</Style>
```

Code snippet FoodSummary.xaml

With the custom template for the chart control and the TextBlock controls defined, you are pretty much done with the user interface.

# Database, Data Access

As stated in the design, no further work is necessary for the database and data access layers. Instead, you simply will be making modifications to the existing FoodService and the LINQ to SQL entities you created previously.