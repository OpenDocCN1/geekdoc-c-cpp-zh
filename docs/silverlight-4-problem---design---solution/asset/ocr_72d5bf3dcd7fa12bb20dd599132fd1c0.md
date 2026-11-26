Once the cell editing templates are taken care of, adding the code to actually save the changes to the database is simple. Once again, you are hooking up to the RowEditEnded event for each DataGrid and making a call to SubmitChanges using the ExerciseContext.

![](bbox=[0.08, 0.16, 0.13, 0.23])

```
CardioLogRow.RowEditEnded += new
EventHandler<DataGridRowEditEndedEventArgs>(ExerciseLog_RowEditEnded);
ActivityLogRow.RowEditEnded += new
EventHandler<DataGridRowEditEndedEventArgs>(ExerciseLog_RowEditEnded);
WeightTrainingLog.RowEditEnded += new
EventHandler<DataGridRowEditEndedEventArgs>(ExerciseLog_RowEditEnded);
private void ExerciseLog_RowEditEnded(object sender,
DataGridRowEditEndedEventArgs e)
{
    // Submit any exercise log changes and refresh the DataGrid
    if (context.HasChanges)
    context.SubmitChanges();
}
```

That takes care of implementing the create, read, and update scenarios for each of the DataGrid controls. The only thing left is to work out the details of the delete operation and the CheckBox select/deselect logic.

# Using the VisualTreeHelper

When you were working with the food log page, you only had to worry about one DataGrid control. This made the logic for the CheckBox header column pretty straightforward. You could safely iterate through all of the food log entries loaded by the DomainContext. The fact that each of the DataGrid controls on the exercise log page filters entries based on the associated exercise type means that you can't just iterate through all the loaded exercise log entries in order to determine which CheckBox controls to toggle.

One solution might be to iterate through all of the loaded exercise log entries and create a large switch statement based on the exercise type in order to determine which DataGrid contains the header CheckBox that was clicked. A better method is to find a way to iterate specifically through the ItemsSource collection on the DataGrid that is hosting the column header CheckBox that was actually clicked. Unfortunately, a brief glance at the Parent property of the column header CheckBox control does not show a DataGrid control. So how do you find out what DataGrid is actually hosting the control? The answer lies in using the Silverlight methods available for walking up the visual tree of controls. You can use the VisualTreeHelper.GetParent method, passing the header CheckBox as a parameter, and walk through the tree of parent controls until you eventually reach the DataGrid hosting the control. Rather than make a ton of nested calls to this method,