| MASK CHARACTER | DESCRIPTION |
| :--- | :--- |
| \\ | Treat the next character in the mask string as a literal. This enables you to include the #, &, A, and ? characters in the mask. This character is treated as a literal for masking purposes. |
| & | Character placeholder. Valid values for this placeholder are ANSI characters in the following ranges: 32–126 and 128–255. |
| > | Converts all the characters that follow to uppercase |
| < | Converts all the characters that follow to lowercase |
| A | Alphanumeric character placeholder (entry required); e.g., a–z, A–Z, or 0–9 |
| a | Alphanumeric character placeholder (entry optional) |
| 9 | Digit placeholder (entry optional); e.g., 0–9 |
| C | Character or space placeholder (entry optional). This operates exactly like the & placeholder and ensures compatibility with Microsoft Access. |
| ? | Letter placeholder; e.g., a–z or A–Z |
| Literal | All other symbols are displayed as literals — that is, as themselves. |

Literal characters are simply inserted automatically by the MaskedTextBox control. If you have literal characters for the parentheses in a phone number, for example, the user need not type these in order for them to show up in the text area of the control.

As an example of a mask, suppose that you have an account number that must consist of exactly two uppercase letters and five digits. You could construct a mask of >??00000. The first character forces all letters to uppercase. The two question marks specify two required alphabetic characters, and the five zeros specify five required digits.

Once you have set the Mask for the MaskedTextBox, all entries in the control will be coerced to the mask pattern. Keystrokes that don't conform will be thrown away.

# Validating Data Entry

Most controls that you place on a form require that its content be validated in some way. A TextBox might require a numeric value only or simply require that the user provide any value and not leave it blank.

The ErrorProvider component discussed earlier makes this task significantly easier than it was in previous versions. To illustrate the use of an ErrorProvider in data validation, create a new Windows Application project and change the Text property for the blank form to Data Validation Demo. Then place two TextBox controls on the form that will hold a user ID and password, as shown in Figure 14-21.

![](bbox=[0.75, 0.64, 0.93, 0.73])

FIGURE 14-21

Name the first text box UserNameTextBox and name the second text box PasswordTextBox. Drag an ErrorProvider onto the form, which will cause it to appear in the component tray. In the next section, you'll add the code that simply verifies that the user has filled in both text boxes and then provides a visual indication, via the ErrorProvider, if either of the fields has been left blank.

# The Validating Event

The Validating event fires when your control begins its validation. It is here that you need to both place the code that validates the control and set a visual indication for an error. Insert the following code to see this in action:

```
Private Sub UserNameTextBox_Validating(ByVal sender As Object, _
    ByVal e As System.ComponentModel.CancelEventArgs) _
    Handles UserNameTextBox.Validating
    If userNameTextBox.Text = "" Then
    ErrorProvider1.SetError(UserNameTextBox, "User Name cannot be blank")
```