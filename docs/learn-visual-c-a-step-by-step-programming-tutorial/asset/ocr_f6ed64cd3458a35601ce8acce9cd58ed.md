# DateTimePicker Control

# In Toolbox:

![](bbox=[0.43, 0.08, 0.57, 0.11])

# On Form (Default Properties):

![](bbox=[0.38, 0.17, 0.62, 0.2])

The **DateTimePicker** control works like the MonthCalendar control with a different interface and formatting options. It allows the user to select a single date. The selected date appears in a combo box. The calendar portion is available as a ‘drop down.’ This control can also be used to select a time; we won’t look at that option.

# DateTimePicker Properties:

+   - **Name**: Gets or sets the name of the date/time picker control (three letter prefix for label name is **dtp**).
+   - **BackColor**: Get or sets the control background color.
+   - **Font**: Gets or sets font name, style, size.
+   - **ForeColor**: Gets or sets color of text or graphics.
+   - **Format**: Gets or sets the format of the date displayed in the control.
+   - **MaxDate**: Gets or sets the maximum allowable date.
+   - **MinDate**: Gets or sets the minimum allowable date.
+   - **Value**: Gets or sets the date value assigned to the control.

# DateTimePicker Events:

+   - **ValueChanged**: Occurs when the **Value** property changes (**default** event).

# Typical use of **DateTimePicker** control:

+   - Set the **Name** and Format properties.
+   - When needed, read **Value** property for selected date.