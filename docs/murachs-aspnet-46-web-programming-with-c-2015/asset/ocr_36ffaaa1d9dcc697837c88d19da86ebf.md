# Common web server control properties

| Property | Description |
| :--- | :--- |
| AutoPostBack | Determines whether the page is posted back to the server when the value of the control changes. Available with controls like check boxes, text boxes, and lists. The default value is False. |
| CausesValidation | Determines whether the validation specified by the validation controls is done when a button control is clicked. The default value is True. |
| EnableViewState | Determines whether the control maintains its view state between HTTP requests. The default value is True. |
| Enabled | Determines whether the control is functional. The default value is True. |
| Height | The height of the control. |
| ID | The name that's used to refer to the control. |
| Runat | Indicates that the control will be processed on the server by ASP.NET. |
| TabIndex | Determines the order in which the controls on the form receive the focus when the Tab key is pressed. A value of -1 means the control isn't included in the tab order. |
| Text | The text that's displayed in the control. |
| ToolTip | The text that's displayed when the user hovers the mouse over the control. |
| Visible | Determines whether a control is displayed or hidden. |
| Width | The width of the control. |

# Common properties of drop-down list and list box controls

| Property | Description |
| :--- | :--- |
| Items | The collection of ListItem objects that represents the items in the control. Although you can set the values for these list items at design time, you normally use code to add, insert, and remove the items in a drop-down list or list box. |
| SelectedItem | The ListItem object for the currently selected item. |
| SelectedIndex | The index of the currently selected item starting from zero. If no item is selected in a list box, the value of this property is -1. |
| SelectedValue | The value of the currently selected item. |

# Note

+   • When buttons are clicked, they always post back to the server or display other pages. That's why they don't have AutoPostBack properties.