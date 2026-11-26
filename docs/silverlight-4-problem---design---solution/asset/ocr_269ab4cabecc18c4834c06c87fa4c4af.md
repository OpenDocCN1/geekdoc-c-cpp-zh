You can also apply a set of rights to all available entities instead of doing so on a per entity basis. For example, if you want to give read access to both the Exercises and Foods entities instead of setting the AllRead right on each individual entity you could do so with the following line:

```
config.SetEntitySetAccessRule("**", EntitySetRights.AllRead);
```

If you want to give all entity sets read and delete permissions you could opt to even combine permissions in one line using the | operator.

```
config.SetEntitySetAccessRule("**", EntitySetRights.AllRead | EntitySetRights.WriteDelete);
```

Getting back to the example, you want to give full read access to both the Foods and Exercises properties so the easiest way to go about this is to use the AllRead rights setting, which covers reading single and multiple rows. Listing 2-20 shows the updated DataService class with the entity rights set and the custom FitnessTrackerPlusContext being used.

```
LISTING 2-20: FitnessTrackerPlus.svc.cs (located in the ADODataServicesSample project)
using System.Data.Services;
namespace ADODataServicesSample.Web
{
    public class FitnessTrackerPlus : DataService<FitnessTrackerPlusContext>
    {
        public static void InitializeService(IDataServiceConfiguration config)
        {
            config.SetEntitySetAccessRule("**", EntitySetRights.All);
        }
    }
}
```

At this point, you can access the service right through the browser and even query the data. The ADO.NET Data Services framework maps specific CRUD style requests to the available HTTP verbs. Table 2-4 shows how each HTTP verb maps to a data service operation.

| OPERATION | VERB |
|---|---|
| Read | GET |
| Create | POST |
| Update | PUT |
| Delete | DELETE |