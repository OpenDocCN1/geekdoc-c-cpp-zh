> Creating an implementation of this interface is beyond the scope of this book but there have been some attempts made on sites such as http://www.codeplex.com that provide full implementations for LINQ to SQL DataContext classes as well as for potential custom business objects.

Rather than fight with a ton of custom code to implement IUpdateable on the custom context object, let's take a look at what it takes to make use of the ADO.NET Data Services with the Entity Framework, which has full support for all CRUD operations already built into the framework. In this next example, you must first add a new ADO.NET Entity Data Model file to the ASP.NET project called FitnessTrackerPlus. You should include both the foods and exercises tables that are located in the FitnessTrackerPlus.mdf file. Next, you need to add a new ADO.NET Data Service called FitnessTrackerPlus.svc. As in the previous example, you need to specify the DataContext class type in the DataService template definition. In this case, you simply add the FitnessTrackerPlusEntities type that was created with the Entity Framework. As before, you must set the access rights. This time, let's enable the full CRUD operations on the exercises entity but only enable read operations on the foods. Listing 2-21 shows the updated FitnessTrackerPlus service implementation.

# LISTING 2-21: FitnessTrackerPlus.svc.cs (located in the ADODataServicesEntitiesSample project)

```
using System.Data.Services;
using DataServicesEntitiesSample.Web.Data;

namespace DataServicesEntitiesSample.Web.Services
{
    public class FitnessTrackerPlus : DataService<FitnessTrackerPlusEntities>
    {
        // This method is called only once to initialize service-wide policies.
        // In this case you are giving read-only access to the foods table,
        // and full access to the exercises table
        public static void InitializeService(IDataServiceConfiguration config)
        {
            config.SetEntitySetAccessRule("foods",
                EntitySetRights.AllRead);
            config.SetEntitySetAccessRule("exercises",
                EntitySetRights.All);
            config.DataServiceBehavior.MaxProtocolVersion =
                DataServiceProtocolVersion.V2;
        }
    }
}
```

Now that you have the service implementation created and the FitnessTrackerPlus.edmx file configured with the foods and exercises tables, it's time to access the service from a Silverlight client. To