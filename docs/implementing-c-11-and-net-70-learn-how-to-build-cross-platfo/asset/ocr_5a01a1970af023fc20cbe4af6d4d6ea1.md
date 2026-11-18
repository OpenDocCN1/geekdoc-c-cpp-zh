```
[StringLength(20)]
public string FirstName { get; set; }
[StringLength(20)]
public string LastName { get; set; }
public DateTime DateOfBirth { get; set; }

[NotMapped]
public string FullName => FirstName + " " + LastName;
}
```

We will then modify our Employee record so it inherits from this base record:

```
namespace MvcDataApp.Models;
```

```
public record Employee : Person
{
    public DateTime StartDate { get; set; }
    public int JobId { get; set; }

    public Job Job { get; set; }
    public ICollection<Shift> Shifts { get; set; }
}
```

Then, we will add a Supervisor.cs file, which will contain a record that will inherit from an Employee record:

```
namespace MvcDataApp.Models;
```

```
public record Supervisor : Employee
{
    public int TeamSize { get; set; }
}
```

Here is how different mapping types will work. If we are to use TPH, we will have a single table in the database because we have only one inheritance hierarchy (Person to Employee to Supervisor). If we were to use TPT, we would have three tables, one for Person, one for Employee, and one for Supervisor. Each table will only have those fields that correspond to the properties of the original entity class, except for the Id column, which will be present in all tables. The tables will use this column to link to each other. If we use the newly added TPC mapping, we will have two tables: Supervisors and Employees. Person entity will not have a table associated with it