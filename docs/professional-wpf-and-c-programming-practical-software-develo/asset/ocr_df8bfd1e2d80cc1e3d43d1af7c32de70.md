# buttonEdit_Click event – C# Code

```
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
```

Based on SingleOrDefault () method with Lambda expression, you can get exactly the record of specific employee as follows.

# Lambda Expressio nn – C# Code

```
```csharp
Employee employee = entity.Employees.SingleOrDefault (
    n => n.EmployeeId == employeeId
);
```
```

If you follow all of the above steps and run your program in Visual Studio, you will get the following output.