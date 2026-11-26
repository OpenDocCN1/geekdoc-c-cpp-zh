
Don't forget that you also need to add the [Include] attribute to both the Exercise entity of the ExerciseLogEntry class as well as the ExerciseType entity of the Exercise class, as shown in the following code:

```csharp
[MetadataTypeAttribute(typeof(Exercise.ExerciseMetadata))]
public partial class Exercise
{
    internal sealed class ExerciseMetadata
    {
        // Metadata classes are not meant to be instantiated.
        private ExerciseMetadata()
        {
        }

        [Include]
        public ExerciseType ExerciseType;
    }
}

[MetadataTypeAttribute(typeof(ExerciseLogEntry.ExerciseLogEntryMetadata))]
public partial class ExerciseLogEntry
{
    internal sealed class ExerciseLogEntryMetadata
    {
        // Metadata classes are not meant to be instantiated.
        private ExerciseLogEntryMetadata()
        {
        }

        [Include]
        public Exercise Exercise;
    }
}
```

Code snippet ExerciseService.metadata.cs

The final area of business logic required here is to ensure that the GlobalCalendar style can update its calendar days to reflect valid log entry dates. In the previous chapter, you created a custom style selector that was used by the GlobalCalendar to style dates that are associated with valid log dates differently from dates with no entries. It won’t make much sense to use the same class for the exercise or measurement log pages so each page will require its own CalendarDayButtonStyleSelector implementation. This means that the ExerciseService will also need a service operation that returns dates that have log entries associated with them. For the exercise log page, you will create a new class called ValidExerciseLogDateSelector and place it in the Utility folder of the Silverlight project. It will have its own collection of valid dates just like the ValidExerciseLogDateSelector did and will call the GetLogEntryDates of the ExerciseService shown here:

```csharp
[Invoke]
public List<DateTime> GetLogEntryDates(int user_id)
{
    List<DateTime> dates = new List<DateTime>();
    var entries = from c in this.DataContext.ExerciseLogEntries
                  where c.user_id == user_id
                  select c.entry_date;

    foreach (DateTime date in entries)
    {
        if (!dates.Contains(date.Date))
            dates.Add(date);
    }
    return dates;
}
```

## User Interface Code Behind

With the business logic complete, it’s once again time to turn your attention to the user interface code behind implementation. As usual, the best place to start is to take a look at what happens when the page is first loaded. To start, you need to ensure that the user can create new exercise log entries. Users will start off by selecting an exercise type, followed by an exercise. If the user selects a weight training exercise, then the muscle group’s ComboBox should be made visible so that the user can filter exercises by the selected muscle group. In order for this to work you need to populate the exercise types and muscle groups by making use of the GetExerciseTypes and GetMuscleGroups methods of the ExerciseContext, as shown in the following code:

![](img/48bd489c833bd759ce4dd6ba5f9656fe_283_0.png)

```csharp
context = this.Resources["ExerciseContext"] as ExerciseContext;
context.Load<ExerciseTypes>(context.GetExerciseTypesQuery(),
    LoadBehavior.RefreshCurrent, (ExerciseTypesLoaded) =>
    {
        if (!ExerciseTypesLoaded.HasError)
        {
            ExerciseTypes.ItemsSource = ExerciseTypesLoaded.Entities;
            ExerciseTypes.SelectedIndex = 0;
        }
    }, null);

context.Load<MuscleGroup>(context.GetMuscleGroupsQuery(),
    LoadBehavior.RefreshCurrent, (MuscleGroupsLoaded) =>
    {
        if (!MuscleGroupsLoaded.HasError)
        {
            MuscleGroups.ItemsSource = MuscleGroupsLoaded.Entities;
            MuscleGroups.SelectedIndex = 0;
        }
    }, null);

Exercises.ItemsSource = context.Exercises;
```

Remember that you already have an ExerciseContext that you can use sitting in the Page.Resources section. You should continue using that instance for any interactions you need to have with the ExerciseService.

## Implementing the ProgressBar Control

I typically like to show a ProgressBar control to users whenever any potentially long running operation is being performed so that users don't sit around wondering what's happening to the user interface. In the food log page you used a ProgressBar with the IsIndeterminate property set to true. You will use the same type of ProgressBar on this page as well. In the food log page, you had to toggle the Visibility property of the ProgressBar before and after any long operations in order to display the status to the user. On this page, you will use a different technique to display the ProgressBar. Instead of toggling the visibility in various calls to the load operation, you will instead use the new element-to-element binding supported by Silverlight. The DomainContext object has an IsLoading property that you can actually bind the ProgressBar to. By doing so any time the DomainContext is performing a load operation, the ProgressBar will automatically be displayed without any additional code on your part. Here is the code to set up the binding between the Visibility property of the ProgressBar and the IsLoading property of the DomainContext:

```csharp
Binding binding = new Binding();
binding.Source = context;
binding.Path = new PropertyPath("IsLoading");
binding.Converter = new ProgressBarVisibilityConverter();
ProgressBar.SetBinding(ProgressBar.VisibilityProperty, binding);
```

![](img/48bd489c833bd759ce4dd6ba5f9656fe_284_0.png)

Because the Visibility property does not directly translate into a bool type property, you need to make use of another IValueConverter class to perform the translation. In this case, you add a new class called ProgressBarVisibilityConverter to the Converters folder in the Silverlight project and add the following code shown in Listing 6-1:

### Listing 6-1: ProgressBarVisibilityConverter.cs

```csharp
using System;
using System.Windows;
using System.Windows.Data;
namespace FitnessTrackerPlus.Converters
{
    public class ProgressBarVisibilityConverter: IValueConverter
    {
    #region IValueConverter Members
    public object Convert(object value, Type targetType, object parameter,
    System.Globalization.CultureInfo culture)
    {
        bool isLoading = (bool)value;
        return (isLoading == true ? Visibility.Visible : Visibility.Collapsed);
    }
    public object ConvertBack(object value, Type targetType,
    object parameter, System.Globalization.CultureInfo culture)
    {
        throw new NotImplementedException();
    }
    #endregion
    }
}
```

## Creating New Exercise Log Entries

After getting all that squared away, you need to turn your attention to actually creating new exercise log entries. Once the exercise types and muscle groups ComboBox controls are populated, you need to write some code to handle the SelectionChanged event in order to populate the Exercises ComboBox with appropriate exercises. In the case of the exercise types ComboBox if the weight training type is selected then the muscle groups ComboBox needs to be made visible; otherwise, just retrieve the list of exercises for the selected type using the GetExercisesByType query, as shown in the following code:

![](img/48bd489c833bd759ce4dd6ba5f9656fe_285_0.png)

```csharp
ExerciseTypes.SelectionChanged += (se, ev) =>
{
    ExerciseType selectedType = ExerciseTypes.SelectedItem as ExerciseType;
    if (selectedType.id > 0)
    {
        if (selectedType.type_name == "Weight Training")
        {
            MuscleGroups.Visibility = Visibility.Visible;
            Exercises.Visibility = Visibility.Collapsed;
        }
        else
        {
            context.Load<FitnessTrackerPlus.Web.Data.Exercise>(
                context.GetExercisesByTypeQuery(Globals.CurrentUser.Id, selectedType.id),
                LoadBehavior.RefreshCurrent, (ExercisesLoaded) =>
                {
                    if (!ExercisesLoaded.HasError)
                        Exercises.Visibility = Visibility.Visible;
                }, null);
        }
        MuscleGroups.Visibility = Visibility.Collapsed;
    }
    else
    {
        MuscleGroups.Visibility = Visibility.Collapsed;
        Exercises.Visibility = Visibility.Collapsed;
    }
};
```

Code snippet ExerciseLog.xaml.cs

The same basic technique applies to the muscle groups ComboBox with the only difference being that the GetExercisesByMuscleGroup query should be used instead:

```csharp
MuscleGroups.SelectionChanged += (se, ev) =>
{
    MuscleGroup selectedGroup = MuscleGroups.SelectedItem as MuscleGroup;

    if (selectedGroup.Id > 0)
    {
        context.Load<FitnessTrackerPlus.Web.Data.Exercise>(
            context.GetExercisesByMuscleGroupQuery(Globals.CurrentUser.Id, selectedGroup.Id),
            LoadBehavior.RefreshCurrent, (ExercisesLoaded) =>
            {
                if (!ExercisesLoaded.HasError)
                    Exercises.Visibility = Visibility.Visible;
            }, null);
    }
    else
        Exercises.Visibility = Visibility.Collapsed;
};
```

Code snippet ExerciseLog.xaml.cs

> Note that in both cases you should set the LoadBehavior to RefreshCurrent. This needs to be done to ensure that the list of exercises cleared of existing values before repopulating. If you fail to set this option, the list of exercises will just continue to grow depending on the exercise type or muscle group selection. For example, if a user selects cardio exercises, the Exercises ComboBox control will be filled with cardio type exercises. Because by default the LoadBehavior for Load calls is set to KeepCurrent, if the user then selected the activities exercise type, the list of activities would be appended to the list of exercises and now the Exercises ComboBox would display exercises for both exercise types, which is not what you want here.
