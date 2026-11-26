
```
<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto" />
        <RowDefinition Height="*" />
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Grid.Row="0" Style="{StaticResource SummaryTextStackPanelStyle}" />
        <TextBlock Text="{Binding Path=total_calories, Converter={StaticResource ResourceConverter, ConverterParameter='Total Calories Burned: {0}'}" Style="{StaticResource SummaryTextStyle}" />
    </StackPanel>
    <charting:Chart x:Name="ExerciseSummaryChart" Grid.Row="1" Style="{StaticResource ExerciseSummaryChartStyle}">
        <charting:Chart.Series>
            <charting:BarSeries ItemsSource="{Binding}" DependentValuePath="Value" IndependentValuePath="Key" />
        </charting:Chart.Series>
    </charting:Chart>
</Grid>
</StackPanel>
</Border>
</UserControl>
```

## Database, Data Access

Once again, no work is necessary in the database or data access layers.

## Business Logic

The business logic for the ExerciseSummary control will follow the same basic technique used for the FoodSummary control. Here you modify the existing ExerciseService, adding both a DailyExerciseSummary class and a GetDailyExerciseSummary method that has been marked with the [Invoke] attribute. The following code shows both the DailyExerciseSummary class along with the implementation behind the required GetDailyExerciseSummary method.

![](img/48bd489c833bd759ce4dd6ba5f9656fe_356_0.png)

```
[EnableClientAccess()] public class DailyExerciseSummary {
    public DateTime entry_date { get; set; }
    public double? total_calories { get; set; }
    public double? calories_from_cardio { get; set; }
    public double? calories_from_weight_training { get; set; }
    public double? calories_from_activities { get; set; }
}

public DailyExerciseSummary GetDailyExerciseSummary(int user_id, DateTime entry_date) {
{
List<ExerciseLogEntry> entries = GetExerciseLogEntries(entry_date,
user_id).ToList();
DailyExerciseSummary summary = new DailyExerciseSummary
{
    total_calories = 0,
    calories_from_cardio = 0,
    calories_from_activities = 0,
    calories_from_weight_training = 0
};

if (entries.Count() > 0)
{
    summary.total_calories = entries.Sum(e => e.calories);

    if (summary.total_calories > 0)
    {
    summary.calories_from_cardio += entries.Where(e =>
e.Exercise.ExerciseType.type_name == "Cardio").Sum(e => e.calories);
    summary.calories_from_weight_training += entries.Where(e =>
e.Exercise.ExerciseType.type_name == "Weight Training").Sum(e => e.calories);
    summary.calories_from_activities += entries.Where(e =>
e.Exercise.ExerciseType.type_name == "Activities").Sum(e => e.calories);
    }
}
summary.entry_date = entry_date;
return summary;
}
```

Code snippet ExerciseService.cs

As you can see, there isn't much to the implementation other than getting the sum of the total calories burned from all of the exercise log entries. In addition, you are also totaling up all of the calories burned based on the type of exercise that was entered in the log. The user interface will use this to create the column chart and each exercise type will be represented by its own column.

## User Interface Code Behind

The ExerciseSummary control also implements the IDailySummary interface and that is where you will be placing all of the code. The ExerciseSummary doesn't require the extra workaround step that the FoodSummary control needed, so the implementation shown here in Listing 8-4 for the LoadSummary method uses less code.

## LISTING 8-4: ExerciseSummary.xaml.cs

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Windows.Controls;
using System.Windows.Controls.DataVisualization.Charting;
using FitnessTrackerPlus.Web.Services;

namespace FitnessTrackerPlus.Views.Dashboard
{
    public partial class ExerciseSummary : UserControl, IDailySummary
    {
        private ExerciseContext context = new ExerciseContext();

        public ExerciseSummary()
        {
            InitializeComponent();
        }

        #region IDailySummary Members

        public void LoadSummary(int user_id, DateTime summary_date)
        {
            context.Load<DailyExerciseSummary>(context.
                GetDailyExerciseSummaryQuery(user_id, summary_date),
            (SummaryLoaded) =>
            {
                if (!SummaryLoaded.HasError)
                {
                    IEnumerable<DailyExerciseSummary> enumerator =
                        SummaryLoaded.Entities.GetEnumerator();
                    enumerator.MoveNext();

                    this.DataContext = enumerator.Current;

                    // Create a new KeyValuePair list with the
                    // data for the pie chart
                    List<KeyValuePair<string, double>> data = new
                        List<KeyValuePair<string, double>>();

                    data.Add(new KeyValuePair<string, double>("Cardio",
                        enumerator.Current.calories_from_cardio));
                    data.Add(new KeyValuePair<string, double>("Weight
                        Training", enumerator.Current.calories_from_weight_training));
                    data.Add(new KeyValuePair<string, double>("Activities",
                        enumerator.Current.calories_from_activities));

                        ExerciseSummaryChart.DataContext = data;
                    }
                }, null);
        }

        #endregion
    }
}
```

Once you are complete with the code behind page you can run the application at this point and add some entries to the current exercise log. Once completed, if you navigate back to the dashboard page, you should see an ExerciseSummary similar to the one in Figure 8-4.

![](img/48bd489c833bd759ce4dd6ba5f9656fe_359_0.png)

## Measurement Summary

The MeasurementSummary is intended to give users a quick insight into how they are progressing toward their fitness goals. The design calls for the display of the most recently logged values for all of the standard measurements as well as the most up-to-date image that has been uploaded to the site if one has been made available. Many of the same techniques that were used for the food and ExerciseSummary controls will be used here as well with the exception of the Chart control. Because you only really have room for the text-based measurement values and the accompanying image, you won't be able to add any kind of Chart control to the user interface for this control.

## User Interface

Just as you did with the previous summary controls, you need to make use of the Grid control to provide a container for the text-based values as well as the Image control that will make up the MeasurementSummary. I've already covered code in the previous summary controls, so I won't be duplicating that here. Because the design calls for a text-based representation of the standard measurement values, you need to make a decision between declaring XAML for a bunch of TextBlock controls or coming up with an alternate solution. I'm not a big fan of writing tons of TextBlock XAML code in this situation, however, because you can easily achieve the same thing with a simple customized ListBox control. This results in much less XAML code and a cleaner look. You have already seen the creation of a custom ListBox in the previous dashboard chapter when you created the site announcements feature. In that instance, you added HyperlinkButton controls to the ItemContainerStyle. This time you will simply create an ItemContainerStyle that incorporates a single TextBlock control. The following code shows the declaration of the custom ListBox that will hold the standard measurements.

```xml
<Style x:Key="MeasurementListItemStyle" TargetType="ListBox">
    <Setter Property="BorderThickness" Value="0" />
    <Setter Property="Background" Value="Transparent" />
    <Setter Property="Margin" Value="-10,0,0,0" />
    <Setter Property="MinHeight" Value="150" />
    <Setter Property="ScrollViewer.HorizontalScrollBarVisibility"
        Value="Hidden" />
</Style>
<Style x:Key="MeasurementListItemStyle" TargetType="TextBlock">
    <Setter Property="Margin" Value="0,5,0,0" />
</Style>
<ListBox x:Name="MeasurementList" Grid.Column="0" Style="{StaticResource MeasurementListStyle}" ItemsSource="{Binding Path=values}">
    <ListBox.ItemsPanel>
        <ItemsPanelTemplate>
            <StackPanel />
        </ItemsPanelTemplate>
    </ListBox.ItemsPanel>
</ListBox>
```

![](img/48bd489c833bd759ce4dd6ba5f9656fe_359_1.png)
