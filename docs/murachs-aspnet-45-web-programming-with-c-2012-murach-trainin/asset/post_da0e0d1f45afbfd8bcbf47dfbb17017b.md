
## Properties of the compare validator

| Property | Description |
|---|---|
| ValueToCompare | The value that the control specified in the ControlToValidate property should be compared to. |
| Operator | The type of comparison to perform (Equal, NotEqual, GreaterThan, GreaterThanEqual, LessThan, LessThanEqual, or DataTypeCheck). |
| Type | The data type for the comparison (String, Integer, Double, Date, or Currency). |
| ControlToCompare | The ID of the control that the value of the control specified in the ControlToValidate property should be compared to. |

## A compare validator that checks for a value greater than zero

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

## A compare validator that checks for an integer value

```xml
<asp:TextBox ID="txtQuantity" runat="server"></asp:TextBox>&nbsp;
<asp:CompareValidator ID="CompareValidator2" runat="server"
    ControlToValidate="txtQuantity"
    Operator="DataTypeCheck"
    Type="Integer"
    ErrorMessage="Quantity must be an integer.">
</asp:CompareValidator>
```

## A compare validator that compares the values of two text boxes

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

## Description

- The compare validator compares the value entered into a control with a constant value or with the value entered into another control.
- You can also use the compare validator to check that the user entered a specific data type.

## How to use the range validator

The range validator, shown in figure 7-6, validates user input by making sure that it falls within a given range of values. To specify the valid range, you set the MinimumValue and MaximumValue properties. You must also set the Type property to the type of data you're checking. For instance, the first example in this figure checks that the user enters an integer between 1 and 14 into a text box.

The second example in this figure shows how you can set the range for a range validator at runtime. Here, you can see that the MinimumValue and MaximumValue properties aren't set when the range validator is declared. Instead, they're set when the page is loaded for the first time. In this case, the MinimumValue property is set to the current date, and the MaximumValue property is set to 30 days after the current date.

Like the compare validator, you should realize that the range validator will pass its validation test if the user doesn't enter anything into the associated control. Because of that, you'll need to use a required field validator along with the range validator if the user must enter a value.

## Properties of the range validator

| Property | Description |
|---|---|
| MinimumValue | The minimum value allowed for the control. |
| MaximumValue | The maximum value allowed for the control. |
| Type | The data type for the comparison (String, Integer, Double, Date, or Currency). |

## A range validator that checks for a numeric range

```html
<asp:TextBox ID="txtDays" runat="server" />
<asp:RangeValidator ID="RangeValidator1" runat="server"
    ControlToValidate="txtDays"
    Type="Integer"
    MinimumValue="1"
    MaximumValue="14"
    ErrorMessage="Days must be between 1 and 14." />
```

## How to set a range at runtime

## A range validator that checks a date range that's set at runtime

```html
<asp:TextBox ID="txtArrival" runat="server" />
<asp:RangeValidator ID="valArrival" runat="server"
    ControlToValidate="txtArrival"
    Type="Date"
    ErrorMessage="You must arrive within 30 days." />
```

## Code that sets the minimum and maximum values when the page is loaded

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    if (!IsPostBack)
    {
        valArrival.MinimumValue
            = DateTime.Today.ToShortDateString();
        valArrival.MaximumValue
            = DateTime.Today.AddDays(30).ToShortDateString();
    }
}
```

## Description

- The range validator checks that the user enters a value that falls within the range specified by the MinimumValue and MaximumValue properties. These properties can be set when the range validator is created or when the page is loaded.
- If the user enters a value that can't be converted to the correct data type, the validation fails.
- If the user doesn't enter a value in the input control, the range validator passes its validation test. As a result, you should also provide a required field validator if a value is required.

## How to use the regular expression validator

A regular expression is a string made up of special pattern-matching symbols. You can use regular expressions with the regular expression validator to make sure that a user's entry matches a specific pattern, like one for a zip code, phone number, or email address. Figure 7-7 shows how to use the regular expression validator.

As you can see, the ValidationExpression property specifies the regular expression the input data must match. For instance, the code for the first regular expression validator in this figure specifies that the input data must contain five decimal digits (\d{5}). And the regular expression for the second validator specifies that the input data must be in the format of a U.S. phone number.

If you access the Regular Expression Editor that's shown in this figure, you can select one of the expressions provided by Visual Studio. These expressions define common patterns for phone numbers and postal codes in the United States and some other countries, as well as social security numbers, email addresses, and URLs.

You can also create a custom expression that's based on a standard expression by selecting an expression in the Regular Expression Editor so its pattern appears in the text box at the bottom of the dialog box. Then, you can modify the expression and click on the OK button to insert it into the aspx code for the validator. In the next figure, you'll learn more about creating a regular expression.

## A property of the regular expression validator

| Property | Description |
|---|---|
| ValidationExpression | A string that specifies a regular expression. The regular expression defines a pattern that the input data must match to be valid. |

## The Regular Expression Editor dialog box

![](img/5851b0288f4f8850a77a096ee3768af3_266_0.png)

## A regular expression validator that validates five-digit numbers

```xml
<asp:TextBox ID="txtZipCode" runat="server" />&nbsp;
<asp:RegularExpressionValidator ID="RegularExpressionValidator1"
    runat="server" ControlToValidate="txtZipCode"
    ValidationExpression="\d{5}"
    ErrorMessage="Must be a five-digit U.S. zip code.">
</asp:RegularExpressionValidator>
```

## A regular expression validator that validates U.S. phone numbers

```xml
<asp:TextBox ID="txtPhone" runat="server" />&nbsp;
<asp:RegularExpressionValidator ID="RegularExpressionValidator2"
    runat="server" ControlToValidate="txtPhone"
    ValidationExpression="\(?(\d{3})\)?[ .-]?(\d{3})[ .-]?(\d{4})"
    ErrorMessage="Must be a valid U.S. phone number.">
</asp:RegularExpressionValidator>
```

## Description

- The regular expression validator matches the user's entry with the pattern specified by the regular expression that's identified by the ValidationExpression property. If the entry doesn't match the pattern, the validation fails.
- ASP.NET provides some common regular expressions that you can access from the Regular Expression Editor. To display its dialog box, select the validation control, select the ValidationExpression property in the Properties window, and click its ellipsis button.
- You can also use the Regular Expression Editor to create a custom expression that's based on a standard expression. To do that, select the standard expression and then edit it in the Validation Expression text box.
