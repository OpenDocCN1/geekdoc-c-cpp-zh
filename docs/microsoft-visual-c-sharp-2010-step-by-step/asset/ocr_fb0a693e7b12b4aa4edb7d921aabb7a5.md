+   19. Press Enter to return to Visual Studio 2010.

+   20. Add the following statements to the end of the DoWork method. This block of code uses the Where method to filter the employees and return only those in the IT department. The Select method returns the entire row rather than projecting specific columns.

```
Console.WriteLine("\nAll employees in the IT department");
var ITEmployees =
    empTree.Where(e => String.Equals(e.Department, "IT"))
    .Select(emp => emp);

foreach (var emp in ITEmployees)
{
    Console.WriteLine(emp);
}
```

+   21. Add the code shown next to the end of the DoWork method, after the code from the preceding step. This code uses the GroupBy method to group the employees found in the binary tree by department. The outer foreach statement iterates through each group, displaying the name of the department. The inner foreach statement displays the names of the employees in each department.

```
Console.WriteLine("\nAll employees grouped by department");
var employeesByDept = empTree.GroupBy(e => e.Department);

foreach (var dept in employeesByDept)
{
    Console.WriteLine("Department: {0}", dept.Key);
    foreach (var emp in dept)
    {
        Console.WriteLine("\t{0} {1}", emp.FirstName, emp.LastName);
    }
}
```

+   22. On the Debug menu, click Start Without Debugging. Verify that the output of the application looks like this:

```
List of departments
Department: IT
Department: Marketing
Department: Sales

Employees in the IT department
Id: 1, Name: Janet Gates, Dept: IT
Id: 4, Name: Keith Harris, Dept: IT

All employees grouped by department
Department: IT
Janet Gates
Keith Harris
Department: Marketing
Orlando Gee
David Liu
```