```
empTree.Insert(new Employee
{ Id = 5, FirstName = "David", LastName = "Liu", Department = "Marketing" });
// comment out the rest of the method
...
}
```

**Tip** You can comment out a block of code by selecting the entire block in the Code and Text Editor window and then clicking the Comment Out The Selected Lines button on the toolbar or by pressing Ctrl+E and then pressing C.

**3.** Add the following statements to the `DoWork` method, after building the `empTree` binary tree:

```
Console.WriteLine("All employees");
var allEmployees = from e in empTree
select e;
foreach (var emp in allEmployees)
{
    Console.WriteLine(emp);
}
```

This code generates an enumerable collection of employees named `allEmployees` and then iterates through this collection, displaying the details of each employee.

**4.** Add the following code immediately after the statements you typed in the preceding step:

```
empTree.Insert(new Employee
{
    Id = 7,
    FirstName = "Donald",
    LastName = "Blanton",
    Department = "IT"
});
Console.WriteLine("\nEmployee added");
Console.WriteLine("All employees");
foreach (var emp in allEmployees)
    Console.WriteLine(emp);
}
```

These statements add a new employee to the `empTree` tree and then iterate through the `allEmployees` collection again.

**5.** On the Debug menu, click Start Without Debugging. Verify that the output of the application looks like this:

```
All employees
Id: 1, Name: Janet Gates, Dept: IT
```