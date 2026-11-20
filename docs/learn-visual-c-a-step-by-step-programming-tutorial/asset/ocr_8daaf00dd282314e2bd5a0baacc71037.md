# CheckBox Control

# In Toolbox:

![](bbox=[0.43, 0.08, 0.57, 0.11])

# On Form (Default Properties):

![](bbox=[0.43, 0.17, 0.57, 0.2])

As mentioned earlier, Visual C# features many ‘point and click’ controls that let the user make a choice simply by clicking with the mouse. These controls are attractive, familiar and minimize the possibility of errors in your application. We will see many such controls. The first, the **CheckBox** control, is examined here.

The **CheckBox** control provides a way to make choices from a list of potential candidates. Some, all, or none of the choices in a group may be selected. Check boxes are used in all Windows applications (even the Visual C# IDE). Examples of their use would be to turn options on and off in an application or to select from a ‘shopping’ list.

# CheckBox Properties:

| Name | Gets or sets the name of the check box (three letter prefix for check box name is chk). |
| --- | --- |
| AutoSize | Gets or sets a value indicating whether the label is automatically resized to display its entire contents. |
| BackColor | Get or sets the check box background color. |
| Checked | Gets or sets a value indicating whether the check box is in the checked state. |
| Font | Gets or sets font name, style, size. |
| ForeColor | Gets or sets color of text or graphics. |
| Text | Gets or sets string displayed next to check box. |
| TextAlign | Gets or sets the alignment of text of the check box. |

# CheckBox Methods:

| Focus | Moves focus to this check box. |

# CheckBox Events:

| CheckedChanged | Occurs when the value of the Checked property changes, whether in code or when a check box is clicked (CheckBox **default** event). |
| --- | --- |
| Click | Triggered when a check box is clicked. **Checked** property is |