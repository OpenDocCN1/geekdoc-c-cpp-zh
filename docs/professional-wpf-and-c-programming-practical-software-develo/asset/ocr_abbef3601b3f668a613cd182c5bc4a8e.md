```
{
e.CanExecute = listViewData.SelectedItem != null ;
}
```

As mentioned, if you are selected a row this buttonDelete and DeleteButton are enabled. Otherwise they are disabled.

![](bbox=[0.16, 0.26, 0.87, 0.54])

Rename the method of buttonDelete_Click event handler to DeleteById method, then restructure some code snippet as below.

# DeleteById method – C# Code

```
private bool DeleteById (int employeeId)
{
    // Initializes an Entity Data Model name ERP EF
    using (ERP EF entity = new ERP EF ())
    {
        // Use LINQ method and Lambda Expression to get
        // specific an employee basing on employee Id
        Employee employee = entity.Employees.SingleOrDefault (
        n => n.EmployeeId == employeeId
```