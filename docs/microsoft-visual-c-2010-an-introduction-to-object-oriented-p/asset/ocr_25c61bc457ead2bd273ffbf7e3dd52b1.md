The DateTimePicker Control displays a month calendar when the down arrow is selected. For example, Figure 12-24 shows a DateTimePicker before and after the user clicks the down arrow.

![](bbox=[0.12, 0.15, 0.5, 0.43])

![](bbox=[0.55, 0.15, 0.93, 0.43])

# Figure 12-24 The DateTimePicker Control

When you use the CustomFormat property, the date displayed in a DateTimePicker Control is more customizable than the one in a MonthCalendar. Table 12-11 describes some commonly used DateTimePicker properties and the default event.

| Property or Method | Description |
| :--- | :--- |
| CalendarForeColor | Sets the calendar text color |
| CalendarMonthBackground | Sets the calendar background color |
| CustomFormat | A string value that uses codes to set a custom date and time format. For example, to display the date and time as 02/16/2011 12:00 PM - Wednesday, set this property to "MM'/'dd'/' yyyy hh':'mm tt - dddd". See the CC documentation for a complete set of format string characters. |
| Format | Sets the format for the date or time. Options are Long (for example, Wednesday, February 16, 2011), Short (2/16/2011), and Time (for example, 3:15:01 PM). You can also create a CustomFormat. |
| Value | The data selected by the user |
| ValueChanged() | Default event that is generated when the Value property changes |

# Table 12-11 Commonly used DateTimePicker properties and default event