```
textBoxTelephone.Text = "";
textBoxCellphone.Text = "";
textBoxEmail.Text = "";
comboBoxStates.SelectedValue = null;
}
```

> Note: You can find full source code in WpfAppEntityFramework project.

# 3.6. Insert Data

Following the section of update an employee in database, you can add code snippet for adding new an employee in buttonSave_Click event handler.
The following is an example of a case where this applies.

# buttonSave_Click – C# Code

```
void buttonSave_Click (object sender, RoutedEventArgs e)
{
try
{
//Initializes the Entity Data Model name ERP EF
using (ERP EF entity = new ERP EF ())
{
if (labelId.Content != null &&
labelId.Content.ToString() != "")
{
// Case of update selected employee
}
else
{
// Case of add new employee
var employee = new Employee ()
```