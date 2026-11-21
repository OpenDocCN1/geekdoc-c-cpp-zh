
SelectionStart and SelectionEnd are structures of the DateTime type. The chapter Files and Streams contains additional information about using DateTime objects to determine when files were created, modified, or accessed.

Many business and financial applications use AddDays(), AddMonths(), and AddYears() to calculate dates for events, such as payment for a bill (perhaps due in ten days from an order) or scheduling a salesperson's call-back to a customer (perhaps two months after initial contact). The default event for MonthCalendar is DateChanged(). For example, Figure 12-22 shows a method that executes when the user clicks a MonthCalendar named calendar. A string is created from the literal text “You selected” and the start of the user’s selection is converted to a short string. The message is placed on a Label that has been named messageLabel1. Figure 12-23 shows the output when the user selects March 29, 2011. The date that is ten days in the future is correctly calculated as April 8.

```csharp
private void calendar_DateChanged(object sender, DateRangeEventArgs e)
{
    const int DAYS_TO_ADD = 10;
    string newDate = "You selected " +
        calendar.SelectionStart.ToShortDateString();
    messageLabel.Text = newDate + "\nTen days ahead is " +
        calendar.SelectionStart.AddDays(DAYS_TO_ADD).ToShortDateString();
}
```

Figure 12-22 MonthCalendarDemo application calendar_DateChanged() method

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_594_0.png)

Figure 12-23 Typical execution of MonthCalendarDemo

The DateTimePicker Control displays a month calendar when the down arrow is selected. For example, Figure 12-24 shows a DateTimePicker before and after the user clicks the down arrow.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_595_0.png)

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_595_1.png)

Figure 12-24 The DateTimePicker Control

When you use the CustomFormat property, the date displayed in a DateTimePicker Control is more customizable than the one in a MonthCalendar. Table 12-11 describes some commonly used DateTimePicker properties and the default event.

| Property or Method | Description |
| :--- | :--- |
| CalendarForeColor | Sets the calendar text color |
| CalendarMonthBackground | Sets the calendar background color |
| CustomFormat | A string value that uses codes to set a custom date and time format. For example, to display the date and time as 02/16/2011 12:00 PM - Wednesday, set this property to "MM'/'dd'/' yyyy hh':'mm tt - dddd". See the CC documentation for a complete set of format string characters. |
| Format | Sets the format for the date or time. Options are Long (for example, Wednesday, February 16, 2011), Short (2/16/2011), and Time (for example, 3:15:01 PM). You can also create a CustomFormat. |
| Value | The data selected by the user |
| ValueChanged() | Default event that is generated when the Value property changes |

Table 12-11 Commonly used DateTimePicker properties and default event

## Adding MonthCalendar and DateTimePicker Controls to a Form

- 1. The MonthCalendar and DateTimePicker Controls allow you to retrieve date and time information.
- 2. The default event for MonthCalendar is DateChanged().
- 3. The DateTimePicker Control displays a small clock when you click it.

The false statement is #3. The DateTimePicker Control displays a month calendar when the down arrow is selected.

## Working with a Form's Layout

When you place Controls on a Form in the IDE, you can drag them to any location to achieve the effect you want.

When you drag multiple Controls onto a Form, blue snap lines appear and help you align new Controls with others already in place. Figure 12-25 shows two snap lines that you can use to align a second label below the first one. Snap lines also appear when you place a control closer to the edge of a container than is recommended.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_596_0.png)

Figure 12-25 Snap lines in the Visual Studio Designer

You also can use the Location property in a Control's Properties list to specify a location. With either technique, code like the following is generated:

```
this.label1.Location = new System.Drawing.Point(23, 19);
```

Several other properties can help you manage the appearance of a Form (or other ContainerControl). For example, setting the Anchor property causes a Control to remain at a fixed distance from the side of a container when the user resizes it. Figure 12-26 shows the Properties window for a Label that has been placed on a Form. The Anchor property has a drop-down window that lets you select or deselect the sides to which the label should be anchored. For most Controls, the default setting for Anchor is Top, Left.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_597_0.png)

Figure 12-26 Selecting an Anchor property

Figure 12-27 shows a Form with two labels. On the Form, label1 has been anchored to the top left and label2 has been anchored to the bottom right. The left side of the figure shows the Form as it first appears to the user, and the right side shows the Form after the user has resized it. Notice that in the resized Form, label1 is still the same distance from the top left as it originally was, and label2 is still the same distance from the bottom right as it originally was. Anchoring is useful when users expect a specific control to always be in the same general location in a container.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_597_1.png)

Figure 12-27 A Form with two labels anchored to opposite corners

Setting the **dock property** attaches a Control to the side of a container so that the Control stretches when the container's size is adjusted. Figure 12-28 shows the drop-down Dock Properties window for a Button. You can select any region in the window. Figure 12-29 shows a Button docked to the bottom of a Form before and after the Form has been resized.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_598_0.png)

Figure 12-28 The Dock Properties window

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_598_1.png)

Figure 12-29 A Form with a docked Button

A Form has a **Padding property** that specifies the distance between docked Controls and the edges of the Form. The Padding property has four values—one for each side of the Form (left, top, right, and bottom). They are set to 0 by default. Figure 12-30 shows the docked button from Figure 12-29 when the padding values have been set to 0, 0, 30, 10. The Button is three times further from the right edge of the Form than it is from the bottom.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_599_0.png)

Figure 12-30 A docked button on a Form with padding

A Form also has a MinimumSize property and a MaximumSize property. Each has two values—Width and Height. If you set these properties, the user cannot make the Form smaller or larger than you have specified. If you do not want the user to be able to adjust a Form’s size at all, set the MinimumSize and MaximumSize properties to be equal.

## Understanding GroupBoxes and Panels

Many types of ContainerControls are available to hold Controls. For example, you can use a GroupBox or Panel to group related Controls on a Form. When you move a GroupBox or Panel, all its Controls are moved as a group. To create either of these Controls, you drag it from the Toolbox in the IDE, and then drag the Controls you want on top of it. GroupBoxes can display a caption, but Panels cannot. Panels can include a scroll bar that the user can manipulate to view Controls; GroupBoxes do not have scroll bars. You can anchor or dock Controls inside a GroupBox or Panel, and you can anchor or dock a GroupBox or Panel inside a Form. Doing this provides Control groups that can be arranged easily.

If you place several GroupBox Controls on a Form and several RadioButtons in each GroupBox, then a user can select one RadioButton from each GroupBox instead of being able to select just one RadioButton on a Form. In other words, each GroupBox operates independently.
