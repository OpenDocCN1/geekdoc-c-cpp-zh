
![](img/f685298421d5753c51fd9d68f58028f7_223_0.png)

Now, explore an example for binding data from States table into the SelectedValuePath and DisplayMemberPath properties of comboBoxStates control are described in XAML code as follows.

### Window_Loaded event handler – C# Code

```csharp
void Window_Loaded (object sender, RoutedEventArgs e)
{
    //Initializes the Entity Data Model name ERPEF
    ERPEF entity = new ERPEF ();
    //Get list of States and assign to ItemsSource property
    comboBoxStates.ItemsSource = entity.States.ToList ();
}
```

Here is picture shows the result of running the program in above example.

![](img/f685298421d5753c51fd9d68f58028f7_224_0.png)

## 3.2. LINQ and Lambda Expression

This section is designed to focus simple LINQ syntax by encouraging you to learn and explore about a line of code for combining the lambda expression in LINQ.

> Note: The links below are provided for further information of LINQ and Lambda expression: https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/statements-expressions-operators/lambda-expressions

Here is source code of the LINQ with Lambda expression to get information of specific Employee based on employee id.

### EditEmployee method – C# Code

```csharp
void EditEmployee (int employeeId)
{
    try
    {
        // Initializes the Entity Data Model name ERPEF
        ERPEF entity = new ERPEF ();
        //Get an employee object by using LINQ and Lambda Expression
        Employee employee = entity.Employees.SingleOrDefault (
            n=>n.EmployeeId == employeeId
        );
        if (employee != null)
        {
            //Get an employee properties and assign to controls
            labelId.Content = employee.EmployeeId.ToString ();
            textBoxFirstName.Text = employee.FirstName;
            textBoxLastName.Text = employee.LastName;
            textBoxAddress.Text = employee.Address;
            DateOfBirth.SelectedDate = employee.DateOfBirth;
            textBoxTelephone.Text = employee.Telephone;
            textBoxCellphone.Text = employee.Cellphone;
            textBoxEmail.Text = employee.Email;
            comboBoxStates.SelectedValue = employee.StateCode;
        }
    }
    catch (Exception ex)
    {
        MessageBox.Show (ex.Message);
    }
}
```

## 3.3. Edit Data

To get value for passing to EditEmployee method while press left mouse button on ListView control or click on Edit button, you continue to create the MouseDoubleClick event handler and buttonEdit_Click event handler of Edit button, and here is example looks like.

### buttonEdit_Click event – C# Code

```csharp
private void buttonEdit_Click (object sender, RoutedEventArgs e)
{
    // Get selected item from list view control and cast to an employee object

    Employee employee = (Employee)
    listViewData.SelectedItem;

    // Call EditEmployee method with argument is EmployeeId property
    EditEmployee (employee.EmployeeId);
}
```

Based on SingleOrDefault () method with Lambda expression, you can get exactly the record of specific employee as follows.

### Lambda Expression – C# Code

```csharp
Employee employee = entity.Employees.SingleOrDefault (
    n => n.EmployeeId == employeeId
);
```

If you follow all of the above steps and run your program in Visual Studio, you will get the following output.

![](img/f685298421d5753c51fd9d68f58028f7_227_0.png)

## 3.4. Update Data

Looking at the screenshot in edit window, you can see the information of employee id 3, you can change email to "julien.bien@outlook.com", address to "223 E. Concord Street, Orlando, FL 32801" and state to Florida.

![](img/f685298421d5753c51fd9d68f58028f7_227_1.png)

After clicked the Save button, you can see new changes as following picture.

![](img/f685298421d5753c51fd9d68f58028f7_228_0.png)

Below picture shows a complete execution of a UPDATE action and you can see C# code as follows.

### buttonSave_Click - C# Code

```csharp
void buttonSave_Click (object sender, RoutedEventArgs e)
{
    try
    {
        // Initializes the Entity Data Model name ERPEF
        using (ERPEF entity = new ERPEF ())
        {
            // UPDATE case based on bound value of labelId
            if (labelId.Content != null &&
                labelId.Content.ToString() != "")
            {
                // Get employee id from bound value of labelId
                int employeeId = Convert.ToInt32(labelId.Content);
                // Get specific employee based on value of labelId
                var employee =
                    entity.Employees.SingleOrDefault(
                        n => n.EmployeeId == employeeId
                    );

                // Update new value to properties of employee
                employee.FirstName = textBoxFirstName.Text;
                employee.LastName = textBoxLastName.Text;
                employee.Address = textBoxAddress.Text;
                employee.DateOfBirth = DateOfBirth.SelectedDate;
                employee.Telephone = textBoxTelephone.Text;
                employee.Cellphone = textBoxCellphone.Text;
                employee.Email = textBoxEmail.Text;
                employee.StateCode = Convert.ToString
                    (comboBoxStates.SelectedValue);

                // Call SaveChanges method of DBContext object
                if (entity.SaveChanges() > 0)
                    MessageBox.Show("Success to update");
                else
                {
                    MessageBox.Show("Failed to update employee
                    or nothing changes");
                }
            }
        }
    }
    catch (Exception ex)
    {
        MessageBox.Show(ex.Message);
    }
}
```

The SaveChanges method return the integer number, If the return value is greater than 0, then at least one object is successfully updated. Otherwise, failed updated.

## 3.5. Delete Data

In the above list window, you can see the list of employees are displayed. So, you can select an employee and click the Delete button, a confirmation dialogue will show up and wait for your selection.

Here is scenario I have selected an employee from the above window.

![](img/f685298421d5753c51fd9d68f58028f7_230_0.png)

Click Yes button, employee number 3 will be deleted and you can see new list of employee as follows.

![](img/f685298421d5753c51fd9d68f58028f7_231_0.png)

Let's look at examples of how we can implement C# code in Click event handler for delete employee in database.

### buttonDelete_Click - C# Code

```csharp
void buttonDelete_Click (object sender, RoutedEventArgs e)
{
    // Get selected employee from ListView control
    Employee employee =
        (Employee)listViewData.SelectedItem;
    if (employee != null &&
        MessageBox.Show("Are you sure to delete?", "",
        MessageBoxButton.YesNo) == MessageBoxResult.Yes)
    {
        // Initializes the Entity Data Model name ERPEF
        using (ERPEF entity = new ERPEF ())
        {
            // Get selected employee id base on hidden control
            int employeeId = Convert.ToInt32(labelId.Content);
            // Get selected employee based on Lambda expression
            employee = entity.Employees.SingleOrDefault (
                n => n.EmployeeId == employeeId
            );

            // Select employee from EF object model
            entity.Employees.Remove(employee);

            // Save changes of EF object model by calling
            // the SaveChanges method
            if (entity.SaveChanges()>0)
            {
                MessageBox.Show("Success to delete employee");
                buttonDisplay_Click (sender, e);
                // Can reset employee data on edit window
                buttonAdd_Click (sender, e);
            }
            else
                MessageBox.Show("Failed to delete employee!");
        }
    }
}
```

How to ensure the data deleted on edit window is only reset empty for the WPF controls? Here is example shows how to do it and make sure you call this method in case of successful delete.

### buttonAdd_Click – C# Code

```csharp
void buttonAdd_Click (object sender, RoutedEventArgs e)
{
    labelId.Content = "";
    textBoxFirstName.Text = "";
    textBoxLastName.Text = "";
    textBoxAddress.Text = "";
    DateOfBirth.SelectedDate = null;
    textBoxTelephone.Text = "";
    textBoxCellphone.Text = "";
    textBoxEmail.Text = "";
    comboBoxStates.SelectedValue = null;
}
```

> Note: You can find full source code in WpfAppEntityFramework project.

## 3.6. Insert Data

Following the section of update an employee in database, you can add code snippet for adding new an employee in buttonSave_Click event handler.
The following is an example of a case where this applies.

### buttonSave_Click – C# Code

```csharp
void buttonSave_Click (object sender, RoutedEventArgs e)
{
try
{
//Initializes the Entity Data Model name ERPEF
using (ERPEF entity = new ERPEF ())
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
