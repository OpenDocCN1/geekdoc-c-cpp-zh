# Properties of the CommandEventArgs class

| Property | Description |
|---|---|
| CommandName | The value in the CommandName property for the control that generated the Command event. |
| CommandArgument | The value in the CommandArgument property for the control that generated the Command event. |

# Four buttons in a browser

![](bbox=[0.15, 0.25, 0.28, 0.27])

# The aspx for the four buttons with CommandName attributes

```
<asp:Button ID="btnFirst" runat="server" Text="<<"
CommandName="First" OnCommand="NavigationButtons_Command" />
<asp:Button ID="btnPrevious" runat="server" Text="<"
CommandName="Previous" OnCommand="NavigationButtons_Command" />
<asp:Button ID="btnNext" runat="server" Text=">"
CommandName="Next" OnCommand="NavigationButtons_Command" />
<asp:Button ID="btnLast" runat="server" Text=">>"
CommandName="Last" OnCommand="NavigationButtons_Command" />
```

# An event handler for the Command events of the buttons protected void NavigationButtons_Command(object sender, CommandEventArgs e)

```
{
    switch (e.CommandName)
    {
        case "First":
            this.GoToFirstRow();
            break;
        case "Previous":
            this.GoToPreviousRow();
            break;
        case "Next":
            this.GoToNextRow();
            break;
        case "Last":
            this.GoToLastRow();
            break;
    }
}
```

# Description

+   • The Command event is raised whenever a user clicks a button control. It can be used instead of the Click event when you want to use one event handler for a group of buttons.
+   • The e argument that's passed to a Command event handler is a CommandEventArgs object. It has properties for the CommandName and CommandArgument properties of the control that was clicked.
+   • When a button is clicked, the Click event is raised before the Command event.