In the Visual Studio Solution Explorer, rename Service1.svc to DerbyService.svc and then rename IService1.cs to IDerbyService.cs. If Visual Studio prompts if you would like to rename all project references, click Yes. This step is just a cleanup step to rename the default files Visual Studio creates for you. The IDerbyService interface defines the contract for the service — in other words, this interface will expose the operations the service provides. Change the IDerbyService.cs file to contain the following code:

```
```csharp
using System.Collections.Generic;
using System.ServiceModel;

namespace DerbyNamesService
{
    [ServiceContract]
    public interface IDerbyService
    {
        [OperationContract]
        public IEnumerable<DerbyNames> PlayerNames();

        [OperationContract]
        public IEnumerable<Leagues> Leagues();
    }
}
```
```

With the service contract defined, a class to implement the operations defined by the IDerbyService contract needs to be created. The DerbyService.svc.cs file will implement the contract. In other words, the contract states what the service will do and the DerbyService actually does the work. Open the DerbyService.svc.cs file and replace the existing code with the following code:

```
```csharp
using System.Collections.Generic;
using System.Linq;
using System.ServiceModel.Web;

namespace DerbyNamesService
{
    public class DerbyNames : IDerbyNames
    {
        [WebGet(UriTemplate="*/PlayerNames")]
        public DerbyName GetNames()
        {
            //get all the names from the database.
            var names = new DerbyContext().DerbyNames.ToList();
            return names;
        }

        [WebGet(UriTemplate="*/Leagues")]
        public IEnumerable<Leagues> Leagues()
        {
            //Get all the leagues from the database.
            var leagues = new DerbyContext().Leagues.ToList();
            return leagues;
        }
    }
}
```
```