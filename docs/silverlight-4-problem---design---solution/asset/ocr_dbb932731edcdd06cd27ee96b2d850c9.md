```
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

Code snippet ExerciseLog.xml.cs

As you can see, you want users to be able to set values in a 24-hour range so you need to set the Format property to the CustomTimeFormat “HH:mm:ss”. You also want to make sure users can increment the seconds and minutes fields by a step of one, hence the PopupSecondsInterval and PopupMinutesInterval being set to one. The custom DateTime objects used for the Minimum and Maximum values basically enable users to select any valid 24-hour range for a time. Finally, because the TimePicker control will take up more space than the TextBlock used to display the duration property when the DataGrid is not in editing mode, you are increasing the column width to the size of the TimePicker control before it is actually displayed. This prevents the user from having to manually resize the column to see the entire TimePicker control. Once the user actually makes a selection using the control and the row edit is complete, you still have the problem that the TimePicker will display a DateTime data type. This means that even though the TimePicker allowed the user to select a duration in the “HH:mm:ss” custom format, the TextBlock that displays the duration property will show the complete DateTime value. Because no actual date is used, the user would be presented with a full DateTime string and an invalid date. Of course you don’t want the user to see a date at all here, just the custom time format. Luckily this small problem is easily solved using the new StringFormat attribute in the data binding string of the DataGrid column.