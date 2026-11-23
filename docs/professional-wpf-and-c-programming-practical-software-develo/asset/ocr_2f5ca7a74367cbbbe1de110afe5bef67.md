Next, you must implement ExecuteSave and CanExecuteSave methods, but remember to call SaveData method in ExecuteSave method as follows.

# ExecuteSave method – C# Code

```
public void ExecuteSave (object sender, RoutedEventArgs e)
{
    try
    {
        // Initializes the Entity Data Model name ERP EF
        using (ERPEF entity = new ERPEF ())
        {
            if (labelId.Content != null &&
                labelId.Content.ToString() != "")
            {
                int employeeId = Convert.ToInt32(labelId.Content);
                // Use LINQ method and Lambda expression to get
                // specific employee then update value to properties
                var employee =
                entity.Employees.SingleOrDefault (
                n => n.EmployeeId == employeeId
                );
                employee.FirstName = textBoxFirstName.Text;
                employee.LastName = textBoxLastName.Text;
                employee.Address = textBoxAddress.Text;
                employee.DateOfBirth = DateOfBirth.SelectedDate;
                employee.Telephone = textBoxTelephone.Text;
                employee.Cellphone = textBoxCellphone.Text;
                employee.Email = textBoxEmail.Text;
                employee.StateCode =
                Convert.ToString(comboBoxStates.SelectedValue);
                // Call SaveChanges method to update employee
                // into Entity Data Model
            }
        }
    }
}
```