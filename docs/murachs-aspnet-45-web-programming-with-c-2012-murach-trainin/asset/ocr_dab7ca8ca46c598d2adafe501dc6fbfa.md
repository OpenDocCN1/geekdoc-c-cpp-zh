# Properties of the compare validator

| Property | Description |
|---|---|
| ValueToCompare | The value that the control specified in the ControlToValidate property should be compared to. |
| Operator | The type of comparison to perform (Equal, NotEqual, GreaterThan, GreaterThanEqual, LessThan, LessThanEqual, or DataTypeCheck). |
| Type | The data type for the comparison (String, Integer, Double, Date, or Currency). |
| ControlToCompare | The ID of the control that the value of the control specified in the ControlToValidate property should be compared to. |

# A compare validator that checks for a value greater than zero

```
```xml
<asp:TextBox ID="txtQuantity" runat="server"></asp:TextBox>&nbsp;
<asp:CompareValidator ID="CompareValidator1" runat="server"
    ControlToValidate="txtQuantity"
    Type="Integer"
    Operator="GreaterThan"
    ValueToCompare="0"
    ErrorMessage="Quantity must be greater than zero.">
</asp:CompareValidator>
```
```

# A compare validator that checks for an integer value

```
```xml
<asp:TextBox ID="txtQuantity" runat="server"></asp:TextBox>&nbsp;
<asp:CompareValidator ID="CompareValidator2" runat="server"
    ControlToValidate="txtQuantity"
    Operator="DataTypeCheck"
    Type="Integer"
    ErrorMessage="Quantity must be an integer.">
</asp:CompareValidator>
```
```

# A compare validator that compares the values of two text boxes

```
```xml
<asp:TextBox ID="txtStartDate" runat="server"></asp:TextBox><br /><br />
<asp:TextBox ID="txtEndDate" runat="server"></asp:TextBox>&nbsp;
<asp:CompareValidator ID="CompareValidator1" runat="server"
    ControlToValidate="txtEndDate"
    Operator="GreaterThan"
    Type="Date"
    ControlToCompare="txtStartDate"
    ErrorMessage="End Date must be greater than Start Date.">
</asp:CompareValidator>
```
```

# Description

+   - The compare validator compares the value entered into a control with a constant value or with the value entered into another control.
+   - You can also use the compare validator to check that the user entered a specific data type.