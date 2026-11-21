# A member list that's displayed in the Code Editor window

![](bbox=[0.153, 0.102, 0.831, 0.312])

# The syntax for referring to a member of a class or object

ClassName.MemberName
objectName.MemberName

# Statements that refer to properties

| Code | Description |
|---|---|
| `txtTotal.Text = "10";` | Assigns a string holding the number 10 to the Text property of the text box named txtTotal. |
| `txtTotal.ReadOnly = true;` | Assigns the true value to the ReadOnly property of the text box named txtTotal so the user can't change its contents. |

# Statements that refer to methods

| Code | Description |
|---|---|
| `txtMonthlyInvestment.Focus();` | Uses the Focus method to move the focus to the text box named txtMonthlyInvestment. |
| `this.Close();` | Uses the Close method to close the form that contains the statement. In this example, this is a keyword that is used to refer to the current instance of the class. |

# Code that refers to an event

| Code | Description |
|---|---|
| `btnExit.Click` | Refers to the Click event of a button named btnExit. |

# How to enter member names when working in the Code Editor

+   - To display a list of the available members for a class or an object, type the class or object name followed by a period (called a dot operator, or just dot). Then, you can type one or more letters of the member name, and the Code Editor will select the first entry in the list that matches those letters. Or, you can scroll down the list to select the member you want. Once it’s selected, press the Tab or Enter key to insert the member into your code.
+   - If a member list isn’t displayed, select the Tools➤Options command to display the Options dialog box. Then, expand the Text Editor group, select the C# category, and check the Auto List Members and Parameters Information boxes.