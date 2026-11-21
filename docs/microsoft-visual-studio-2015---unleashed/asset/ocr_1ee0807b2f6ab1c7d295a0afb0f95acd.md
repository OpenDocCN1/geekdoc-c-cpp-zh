[Click here to view code image]()

```
using Microsoft.AspNet.Mvc;

namespace AspNet5AppSample.Controllers
{
    public class CustomerController : Controller
    {
        //GET: </controller>/
        public IActionResult Index()
        {
            return View();
        }
    }
}
```

# ## Adding a DbContext

The CustomerController class will work closely with the model (your data access classes) to handle requests to read and write customer data. Therefore, the class needs an instance of your DbContext object, CustomerDbContext. Recall that you added this to the request pipeline earlier using the Startup.cs file ConfigureServices method. ASP.NET will pass this content to your controller provided you request it in the constructor. The following walks you through creating this code:

+   1. Open the CustomerController class file from Solution Explorer.
+   2. Add a using statement at the top of the class file for AspNet5Unleashed.Models.
+   3. Define a class-level variable to hold an instance of CustomerDbContext. Name this variable db, as in the following:

[Click here to view code image]()

```
private CustomerDbContext db;
```

+   4. Create a constructor at the top of the class (under the class definition). You can use the snippet ctor as a shortcut. Indicate that the constructor takes an instance of CustomerDbContext and then assigns that to the class-level variable db as in the following:

[Click here to view code image]()

```
public CustomerController(CustomerDbContext context)
{
    db = context;
}
```

ASP.NET will now provide the database context object as part of the request when creating an instance of your controller. The next step is to define actual action methods on the controller for returning, editing, creating, and deleting customers. The following sections examine each in turn.