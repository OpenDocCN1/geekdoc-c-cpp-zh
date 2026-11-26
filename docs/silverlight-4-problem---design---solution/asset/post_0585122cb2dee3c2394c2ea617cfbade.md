
```csharp
}), null);
exerciseTypes.SelectionChanged += (sender, e) =>
{
    ExerciseType selected = exerciseTypes.SelectedItem as
ExerciseType;
if (selected != null)
{
    if (selected.id > 0)
    {
        if (selected.type_name == "Weight Training")
            muscleGroups.Visibility = Visibility.Visible;
        else
            muscleGroups.Visibility = Visibility.Collapsed;
    }
    else
        muscleGroups.Visibility = Visibility.Collapsed;
    // The exercise_type field is required so you must
    // set this in order to pass validation
    if (selected.id > 0)
        (CustomExerciseForm.CurrentItem as
FitnessTrackerPlus.Web.Data.Exercise).exercise_type =
        selected.id;
});
})
muscleGroups.SelectionChanged += (sender, e) => ( selectedGroup =
muscleGroups.SelectedItem as MuscleGroup; );
}
```

### Code snippet CustomExercise.xaml.cs

Once the user is finished entering the custom exercise details, you will need to actually create the exercise in the database and, just as you did when providing support for custom foods, you should fire an event to the hosting control so that a new exercise log entry can also be created using the new custom food. Once again, in order to create the new custom food, you should handle the EditEnded event of the DataForm as shown:

```csharp
public delegate void CustomFoodCreatedEventHandler(object sender,
CustomExerciseCreatedEventArgs e);
public event CustomFoodCreatedEventHandler CustomExerciseCreated;
public event EventHandler CustomExerciseCanceled;
CustomExerciseForm.EditEnded += new
EventHandler<DataFormEditEndedEventArgs>(CustomExerciseForm_EditEnded);
private void CustomExerciseForm_EditEnded(object sender,
DataFormEditEndedEventArgs e)
{
    if (e.EditAction == DataFormEditAction.Cancel &&
    CustomExerciseCanceled != null)
    CustomExerciseCanceled(this, null);
    else
    {
    if (CustomExerciseForm.ValidateItem())
    {
    // If validation succeeds then add
    // the exercise to the database
    context.Exercises.Add(CustomExerciseForm.CurrentItem as
    FitnessTrackerPlus.Web.Data.Exercise);
    context.SubmitChanges((ExerciseSubmitted) =>
    {
    if (!ExerciseSubmitted.HasError)
    {
    // If the exercise was a weight training exercise we
    // need to add an entry to the
    // exercises_muscle_groups table
    FitnessTrackerPlus.Web.Data.customExercise customExercise =
    CustomExerciseForm.CurrentItem as FitnessTrackerPlus.Web.Data.Exercise;
    if (customExercise.ExerciseType.type_name ==
    "Weight Training")
    {
    ExerciseMuscleGroup exerciseMuscleGroup = new
    ExerciseMuscleGroup { muscle_group_id = selectedGroup.id, exercise_id =
    customExercise.id };
    context.ExerciseMuscleGroups.Add(
    exerciseMuscleGroup);
    context.SubmitChanges(
    if (!ExerciseMuscleGroupSubmitted.HasError)
    {
    if (CustomExerciseCreated !=
    null)
    CustomExerciseCreated(this,
    new CustomExerciseCreatedEventArgs(customExercise));
    }, null);
    else
    {
    if (CustomExerciseCreated != null )
    CustomExerciseCreated(this, new
    CustomExerciseCreatedEventArgs(customExercise));
    }
    }
    }
    }
    }
}
}
        }, null));
    }

public class CustomExerciseCreatedEventArgs
{
    private FitnessTrackerPlus.Web.Data.Exercise custom_exercise = null;

    public CustomExerciseCreatedEventArgs() { }

    public CustomExerciseCreatedEventArgs(FitnessTrackerPlus.Web.Data.Exercise custom_exercise)
    {
        this.custom_exercise = custom_exercise;
    }

    public FitnessTrackerPlus.Web.Data.Exercise CreatedExercise
    {
        get
        {
            return custom_exercise;
        }
    }
}
```

### Code snippet CustomExercise.xaml.cs

In order to use the CustomExercise control from the ExerciseLog page, you must add an event handler for the Click event of the custom exercise button. In this event handler, you just create a new instance of a CustomExercise control and display it in a new modal ChildWindow.

```csharp
CustomExercise.Click += new RoutedEventHandler(CustomExercise_Click);

private void CustomExercise_Click(object sender, RoutedEventArgs e)
{
    // Show a modal dialog with the create custom exercise form
    ChildWindow modalWindow = new ChildWindow();
    CustomExercise customExercise = new CustomExercise();
    customExercise.CustomExerciseCanceled += (s, ev) => { modalWindow.Close(); };
    customExercise.CustomExerciseCreated += (s, ev) =>
    {
        CreateExerciseLogEntry(ev.CreatedExercise);
        modalWindow.Close();
    };

    customExercise.DataContext = new FitnessTrackerPlus.Web.Data.Exercise();

    modalWindow.Title = "Add Custom Exercise";
    modalWindow.Content = customExercise;
    modalWindow.Show();
}
```

### Code snippet ExerciseLog.xaml.cs

![](img/48bd489c833bd759ce4dd6ba5f9656fe_293_0.png)

## Updating and Deleting Exercise Log Entries

With that code complete, users can now create new exercise log entries using one of the default exercises or by creating their own custom exercises. Next up is providing them with the ability to both update and delete these entries. Because users cannot alter the details of a given exercise entry until it is created, you will need to ensure that updating the entry details is simple and painless. For the most part, the DataGrid columns have their CellEditingTemplate set to a TextBox control that users can use to enter numeric values such as calories, distance, reps, weight, and so on. However, there is one column that you should take a better look at. The duration column in the cardio and activity log is intended to be used by users to enter the total time that they performed the exercise. Ideally, there would be some kind of masked textbox control that you can use similar to the one provided in the Ajax ControlToolkit for ASP.NET based solutions. Although there is no such control in this release of Silverlight, you do have the option of using the new TimePicker control instead. The TimePicker control works only with DateTime types so although you only really care about hours, minutes, and seconds for the duration column, you will still need to use a full DateTime column in the database for the duration field. In order to start using the TimePicker control you first need to add the following namespace declaration at the top of the page:

```xml
xmlns:toolkit="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Input.Toolkit"
```

With the namespace declared, you can easily add the TimePicker to the CellEditingTemplate of the duration column:

```xml
<data:DataGridTemplateColumn.CellEditingTemplate>
<DataTemplate>
<toolkit:TimePicker x:Name="Duration"
SelectedTime="Binding Path=duration, Mode=TwoWay" />
</DataTemplate>
</data:DataGridTemplateColumn.CellEditingTemplate>
```

Because you want the TimePicker to display time in a format such as “HH:mm:ss” you will need to do some additional work. The default behavior of the control does not really work for what you are trying to accomplish. Now, because the control is embedded in a DataTemplate, you can’t just simply access the control and add the required customizations so you will need to hook up the PreparingCellForEdit event on the DataGrid, which is fired as soon as the DataTemplate switches to the CellEditingTemplate. In this event handler, you can easily gain access to the TimePicker control and make the necessary modifications. The following code shows the PreparingCellForEdit event handler and the modifications required to make the TimePicker useful for helping users to enter a duration value:

```csharp
private void ExerciseLogGrid_PreparingCellForEdit(object sender,
DataGridPreparingCellForEditEventArgs e)
{
DataGrid grid = sender as DataGrid;
ExerciseLogEntry entry = e.Row.DataContext as ExerciseLogEntry;
TimePicker duration =
    grid.Columns[e.Column.DisplayIndex].GetCellContent(e.Row) as TimePicker;

if (duration != null)
{
    duration.Minimum = new DateTime(DateTime.Now.Year,
        DateTime.Now.Month,
        DateTime.Now.Day, 0, 0, 0);
    duration.Maximum = new DateTime(DateTime.Now.Year, DateTime.Now.Month,
        DateTime.Now.Day, 23, 59, 59);
    duration.PopupSecondsInterval = 1;
    duration.PopupMinutesInterval = 1;
    duration.Format = new CustomTimeFormat("HH:mm:ss");

    // As entries are created they will default to a duration of null,
    // initialize the TimePicker to 00:00:00
    if (entry.duration == null)
        entry.duration = new DateTime(DateTime.Now.Year, DateTime.Now.Month,
            DateTime.Now.Day, 0, 0, 0);

    // Adjust the column width to fit the TimePicker control
    grid.Columns[e.Column.DisplayIndex].Width =
        new DataGridLength(duration.ActualWidth);
}
```

### Code snippet ExerciseLog.xaml.cs

As you can see, you want users to be able to set values in a 24-hour range so you need to set the Format property to the CustomTimeFormat “HH:mm:ss”. You also want to make sure users can increment the seconds and minutes fields by a step of one, hence the PopupSecondsInterval and PopupMinutesInterval being set to one. The custom DateTime objects used for the Minimum and Maximum values basically enable users to select any valid 24-hour range for a time. Finally, because the TimePicker control will take up more space than the TextBlock used to display the duration property when the DataGrid is not in editing mode, you are increasing the column width to the size of the TimePicker control before it is actually displayed. This prevents the user from having to manually resize the column to see the entire TimePicker control. Once the user actually makes a selection using the control and the row edit is complete, you still have the problem that the TimePicker will display a DateTime data type. This means that even though the TimePicker allowed the user to select a duration in the “HH:mm:ss” custom format, the TextBlock that displays the duration property will show the complete DateTime value. Because no actual date is used, the user would be presented with a full DateTime string and an invalid date. Of course you don’t want the user to see a date at all here, just the custom time format. Luckily this small problem is easily solved using the new StringFormat attribute in the data binding string of the DataGrid column.
