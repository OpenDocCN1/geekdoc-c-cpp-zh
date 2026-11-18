which in our case is Person. TPT is enabled by default, or it can be enabled explicitly by calling the UseTptMappingStrategy method. TPH is enabled by calling the UseTphMappingStrategy method.

Now, after deleting the original database, we can apply TPC while creating a new database. To do so, will replace the script to insert Employee records inside the DbInitializer class with the following:

```
var employees = new Employee[]
{
    new Employee
    {
        Id = 1,
        FirstName="Alexander",
        LastName="Marshall",
        DateOfBirth=DateTime.Parse("1982-09-12"),
        StartDate=DateTime.Parse("2017-09-01"),
        JobId = 2,
    },
    new Employee
    {
        Id=3,
        FirstName="Michael",
        LastName="Davidson",
        DateOfBirth=DateTime.Parse("1989-05-11"),
        StartDate=DateTime.Parse("2010-09-01"),
        JobId = 2,
    },
};
foreach (var e in employees)
{
    context.Employees.Add(e);
}
context.SaveChanges();
```

Then, we will add the following script to insert a Supervisor record:

```
var supervisors = new Supervisor[]
{
    new Supervisor
```