# A property of the required field validator

| Property | Description |
|---|---|
| InitialValue | The initial value of the control that's validated. If this value isn't changed, the validation fails. The default is an empty string. |

# A validator that checks for a required entry

```
<asp:TextBox ID="txtName" runat="server"/></asp:TextBox>&nbsp;
<asp:RequiredFieldValidator ID="RequiredFieldValidator1" runat="server"
ControlToValidate="txtName"
ErrorMessage="You must enter a name." >
</asp:RequiredFieldValidator>
```

# A validator that checks that an initial value is changed

```
<asp:TextBox ID="txtBirthDate" runat="server"></asp:TextBox>&nbsp;
<asp:RequiredFieldValidator ID="RequiredFieldValidator2" runat="server"
ControlToValidate="txtBirthDate"
InitialValue="mm/dd/yyyy"
ErrorMessage="You must enter a birthdate.">
</asp:RequiredFieldValidator>
```

# A required field validator that forces an option to be chosen from a list box

```
<asp:ListBox ID="lstCardType" runat="server">
<asp:ListItem Selected="True" Value="None">Select a credit card</asp:ListItem>
<asp:ListItem Value="Visa">Visa</asp:ListItem>
<asp:ListItem Value="MC">Master Card</asp:ListItem>
<asp:ListItem Value="AmEx">American Express</asp:ListItem>
</asp:ListBox>&nbsp;
<asp:RequiredFieldValidator ID="RequiredFieldValidator3" runat="server"
ControlToValidate="lstCardType"
InitialValue="None"
ErrorMessage="You must select a credit card type.">
</asp:RequiredFieldValidator>
```

# Description

+   • The required field validator checks that the user entered data into an input control.
+   It's typically used with text box controls, but can also be used with list controls.
+   • If you set the InitialValue attribute of a required field validator, you should set the
+   starting value for the field that's being validated to the same value. This technique
+   can be used to show the format that should be used for an entry.