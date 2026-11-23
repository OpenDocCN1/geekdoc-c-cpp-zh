```
public class MenuCardDataModel
{
    public IQueryable<Menu> Menus
    {
        get
        {
            return MenuCard.Instance.Menus.AsQueryable();
        }
    }

    public IQueryable<Category> Categories
    {
        get
        {
            return MenuCard.Instance.Categories.AsQueryable();
        }
    }
}
```

# Data Service

The implementation of the data service MenuDataService derives from the base class DataService<T>. The generic parameter of the DataService<T> class is the class MenuCardDataModel, with the Menus and Categories properties returning IQueryable<T>.

In the InitializeService method, you need to configure the entity and service operations access rules by using the DataServiceConfiguration class. You can pass * for the entity and operations access rules to allow access to every entity and operation. With the enumerations EntitySetRights and ServiceOperationsRights, you can specify whether read and/or write access should be enabled. The MaxProtocolVersion property of the DataServiceBehavior defines what version of the AtomPub protocol should be supported. Version 2 is supported since .NET 4.0 and includes support for some additional features, such as getting the number of items from a list (code file DataServicesSamples/DataServicesHost/MenuDataService.cs):

```
using System.Data.Services;
using System.Data.Services.Common;
using System.Linq;
using System.ServiceModel.Web;

namespace Wrox.ProCSharp.DataServices
{
    public class MenuDataService : DataService<MenuCardDataModel>
    {
        public static void InitializeService(DataServiceConfiguration config)
        {
            config.SetEntitySetAccessRule("Menus", EntitySetRights.AllRead);
            config.SetEntitySetAccessRule("**", EntitySetRights.AllRead);

            config.DataServiceBehavior.MaxProtocolVersion =
                DataServiceProtocolVersion.V2;
        }
    }
}
```

# Hosting the Service

Finally, you need a process to host the application. Later in this chapter, a web application is used for hosting. You can also host the service in any application type that’s supported by WCF; this can be a simple console application or a Windows Service. This sample uses a console application that you can easily change to any other hosting type.