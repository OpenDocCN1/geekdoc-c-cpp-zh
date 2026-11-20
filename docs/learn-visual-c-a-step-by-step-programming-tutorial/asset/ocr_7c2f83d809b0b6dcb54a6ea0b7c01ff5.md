# RadioButton Control

# In Toolbox:

![](bbox=[0.43, 0.08, 0.56, 0.11])

# On Form (Default Properties):

![](bbox=[0.43, 0.17, 0.56, 0.2])

RadioButton controls provide the capability to make a “mutually exclusive” choice among a group of potential candidate choices. This simply means, radio buttons work as a group, only one of which can be selected. Radio buttons are seen in all Windows applications. They are called radio buttons because they work like a tuner on a car radio – you can only listen to one station at a time! Examples for radio button groups would be twelve buttons for selection of a month in a year, a group of buttons to let you select a color or buttons to select the difficulty in a game.

A first point to consider is how do you define a ‘group’ of radio buttons that work together? Any radio buttons placed on the form will act as a group. That is, if any radio button on a form is ‘selected’, all other buttons will be automatically ‘unselected.’ What if you need to make two independent choices; that is, you need two independent groups of radio buttons? To do this requires one of two grouping controls in Visual C#: the GroupBox control or the Panel control. Radio buttons placed on either of these controls are independent from other radio buttons. We will discuss the grouping controls after the RadioButton control. For now, we’ll just be concerned with how to develop and use a single group of radio buttons.

# RadioButton Properties:

| Name | Gets or sets the name of the radio button (three letter prefix for radio button name is rdo). |
| --- | --- |
| AutoSize | Gets or sets a value indicating whether the label is automatically resized to display its entire contents. |
| BackColor | Get or sets the radio button background color. |
| Checked | Gets or sets a value indicating whether the radio button is checked. |
| Font | Gets or sets font name, style, size. |
| ForeColor | Gets or sets color of text or graphics. |
| TextAlign | Gets or sets the alignment of text of the radio button. |

# RadioButton Methods:

| Focus | Moves focus to this radio button. |
| --- | --- |
| PerformClick | Generates a Click event for the button, simulating a click by a user. |

# RadioButton Events: