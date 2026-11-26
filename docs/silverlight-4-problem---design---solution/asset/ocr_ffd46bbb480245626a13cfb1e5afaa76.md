```
}), null);
exerciseTypes.SelectionChanged += (sev, eve) =>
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
    if (select.id > 0)
        (CustomExerciseForm.CurrentItem as
FitnessTrackerPlus.Web.Data.Exercise).exercise_type =
        selected.id;
});
})
muscleGroups.SelectionChanged += (sev, eve) => ( selectedGroup =
muscleGroups.SelectedItem as MuscleGroup; );
}
```

# Code snippet CustomExercise.xaml.cs

Once the user is finished entering the custom exercise details, you will need to actually create the exercise in the database and, just as you did when providing support for custom foods, you should fire an event to the hosting control so that a new exercise log entry can also be created using the new custom food. Once again, in order to create the new custom food, you should handle the EditEnded event of the DataForm as shown:

```
public delegate void CustomFoodCreatedEventHandler(object sender,
CustomExerciseCreatedEventArgs e);
public event CustomFoodCreatedEventHandler CustomExerciseCreated;
public event EventHandler CustomExerciseCanceled;
CustomExerciseForm.EditEnded += new
EventHandler<DataFormEditEndedEventArgs>(CustomExerciseForm_EditEnded);
private void CustomExerciseForm_EditEnded(object sender,
```