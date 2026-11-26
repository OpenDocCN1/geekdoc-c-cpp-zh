# LISTING 2-18 (continued)

```
// TODO: set rules to indicate which entity sets and service
// operations are visible, updatable, etc.
// Examples:
// config.SetEntitySetAccessRule("MyEntitySet",
//     EntitySetRights.AllRead);
// config.SetServiceOperationAccessRule("MyServiceOperation",
//     ServiceOperationRights.All);
config.DataServiceBehavior.MaxProtocolVersion =
    DataServiceProtocolVersion.V2;
}
)
```

As you can see in Listing 2-18, the first thing you need to do is create a data source class that will be used as the DataService type. This class is responsible for actually retrieving and manipulating the data being exposed by the DataService. Most of the time, you would be using a LINQ to SQL DataContext or perhaps an ObjectContext created using the Entity Framework. For this example, let’s just use a custom object context called FitnessTrackerPlusContext. At a minimum, you must add a couple of public properties to the class that are of the type IQueryable in order for ADO.NET Data Services to expose them. Listing 2-19 shows the basic FitnessTrackerPlusContext class with Exercises, and Foods properties that return IQueryable types.

# LISTING 2-19: FitnessTrackerPlusContext.cs (located in the ADODataServicesSample project)

```
using System.Collections.Generic;
using System.Linq;

namespace ADODataServicesSample.Web
{
    public class FitnessTrackerPlusContext
    {
        private List<Exercise> exercises = new List<Exercise>();
        private List<Food> foods = new List<Food>();

        public FitnessTrackerPlusContext()
        {
            // Create an in-memory database for the Context object
            exercises = new List<Exercise>
            {
                new Exercise(1,1,"Barbell Bench Press"),
                new Exercise(2,1,"Treadmill"),
                new Exercise(3,2,"Jogging 5 Miles"),
                new Exercise(4,2,"Baseball Practice - 2 Hrs")
            };

            foods = new List<Food>
            {
```