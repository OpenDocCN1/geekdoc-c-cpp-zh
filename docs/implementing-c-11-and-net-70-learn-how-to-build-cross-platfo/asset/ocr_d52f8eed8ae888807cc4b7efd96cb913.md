```
public record Shift
{
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    public int ShiftId { get; set; }
    [Range(1, 7)]
    public int WeekDay { get; set; }
    public TimeSpan StartTime { get; set; }
    public TimeSpan EndTime { get; set; }
    public int FactoryId { get; set; }
    public int EmployeeId { get; set; }

    public Employee Employee { get; set; }
    public Factory Factory { get; set; }
}
```

We now have entity objects representing all database tables that we have described earlier. The properties in this class map to SQL data types. We can also apply additional constraints on these data types like we are doing with the Range attribute on the WeekDay property. In our example, the only values we are allowing to be inserted into the corresponding integer column are between 1 and 7.

Now, we need to let the Entity Framework know that these objects represent entities in database tables. To do so, we will need to add the so-called database context and register it.

# Adding database context

Database context is a custom class that is derived from DbContext base class of Entity Framework. This class allows us to register all the entity objects that we intend to map to database tables.

In our case, we will call our database context class FactoryManagerContext. To create it, we will create a Data folder inside the root folder of our project and add FactoryManagerContext.cs file to it with the following code:

```
using Microsoft.EntityFrameworkCore;
using MvcDataApp.Models;

namespace MvcDataApp.Data;
```