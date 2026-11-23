
In the Visual Studio Solution Explorer, rename Service1.svc to DerbyService.svc and then rename IService1.cs to IDerbyService.cs. If Visual Studio prompts if you would like to rename all project references, click Yes. This step is just a cleanup step to rename the default files Visual Studio creates for you. The IDerbyService interface defines the contract for the service — in other words, this interface will expose the operations the service provides. Change the IDerbyService.cs file to contain the following code:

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

With the service contract defined, a class to implement the operations defined by the IDerbyService contract needs to be created. The DerbyService.svc.cs file will implement the contract. In other words, the contract states what the service will do and the DerbyService actually does the work. Open the DerbyService.svc.cs file and replace the existing code with the following code:

```csharp
using System.Collections.Generic;
using System.Linq;
using System.ServiceModel.Web;

namespace DerbyNamesService
{
    public class DerbyService : IDerbyService
    {
        [WebGet(UriTemplate="*/PlayerNames")]
        public IEnumerable<DerbyNames> PlayerNames()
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

Previously when Visual Studio asked to rename project references, it was only referring to C# code. The DerbyService.svc markup contains text that needs to be updated. To make the change Visual Studio missed, right-click the DerbyService.svc file and select View Markup as shown in Figure 3-6.

![](img/a2ee65fa12dec630c30eee1873b57f84_78_0.png)

## FIGURE 3-6: View Markup

Change the text Service="DerbyNamesService.Service1" to Service="DerbyNamesService.DerbyService" to match the class renaming you performed earlier. To make the service accessible it needs to be specified in the web.config. In this context, the service endpoint is effectively a web site to which you connect your client code. This site will receive communications from your client over HTTP, and return objects from your data source as text. To specify the service endpoint, insert the following XML as a child node of the system.serviceModel node:

```xml
<services>
  <service name="DerbyNamesService.DerbyService">
    <endpoint binding="webHttpBinding"
              contract="DerbyNamesService.IDerbyService" />
  </service>
</services>
```

To make the service return XML for easy consumption by mobile devices, insert the following XML as a child node of the behaviors node:

```xml
<endpointBehaviors>
    <behavior>
        <webHttp defaultOutgoingResponseFormat="Xml" />
    </behavior>
</endpointBehaviors>
```

The final web.config should look like this:

```xml
<?xml version="1.0"?>
<configuration>
    <system.web>
        <compilation debug="true" targetFramework="4.0" />
    </system.web>
    <system.serviceModel>
        <services>
            <service name="DerbyNamesService.DerbyService">
                <endpoint binding="webHttpBinding"
                    contract="DerbyNamesService.IDerbyService" />
            </service>
        </services>
        <behaviors>
            <endpointBehaviors>
                <behavior>
                    <webHttp defaultOutgoingResponseFormat="Xml" />
                </behavior>
            </endpointBehaviors>
            <serviceBehaviors>
                <behavior>
                    <serviceMetadata httpGetEnabled="true" />
                    <serviceDebug includeExceptionDetailInFaults="false" />
                </behavior>
            </serviceBehaviors>
        </behaviors>
        <serviceHostingEnvironment multipleSiteBindingsEnabled="true" />
    </system.serviceModel>
    <system.webServer>
        <modules runAllManagedModulesForAllRequests="true" />
    </system.webServer>
</configuration>
```

After all that work, the service is coded and configured. Click the solution and start debugging. Visual Studio will launch the ASP.NET Development Server and launch the system default browser with a URL similar to http://localhost:13610. The number is the port on which the ASP.NET Development Server is delivering requests. Add /DerbyService.svc/PlayerNames to the end of the URL to get the PlayerNames. Figure 3-7 shows the result in Google Chrome.

![](img/a2ee65fa12dec630c30eee1873b57f84_80_0.png)

## FIGURE 3-7: Player Names XML result

With the service returning data, you can now have some fun! Using the Chrome Developer Tools will show the service response payload is 3.07KB. You can open the Chrome Developer Tools by using the keystroke Ctrl+Shift+I in Google Chrome. Figure 3-8 shows the Chrome Developer Tools network tab.

![](img/a2ee65fa12dec630c30eee1873b57f84_80_1.png)

## FIGURE 3-8: Chrome Developer Tools network view

An earlier section of this chapter discussed the differences in protocols. Change the protocol to JSON and see what happens. WCF makes this change easy. Open the web.config file and find the webHttp node under the behavior node. Change the defaultOutgoingResponseFormat from XML to JSON. The node should look like this:

```xml
<webHttp defaultOutgoingResponseFormat="Json"/>
```

Then rebuild the project and navigate back to the ASP.NET Development Server URL /DerbyService.svc/PlayerNames. On my machine, Chrome developer tools show the response size is now 2.22KB, which is a 28 percent reduction in size from the XML format. This reduction in size will result in faster transfer times, especially for larger data services. I recommended using JSON as the default data format and providing XML only if the requirements demand it.

The next improvement to make is getting URLs that make more sense. The URL /DerbyService.svc/PlayerNames doesn't look nice. A better URL would be /RollerDerby/PlayerNames. ASP.NET routing is the easiest way to get the URL /RollerDerby/PlayerNames.

Routing is built into ASP.NET, but to get it to work with the service you need to add one reference. Expand the DerbyNamesService project node, right-click References, and select Add Reference to bring up Add Reference dialog box. Select the .NET tab and find System.ServiceModel.Activation. Click OK to add the System.ServiceModel.Activation assembly to the project as shown in Figure 3-9.

![](img/a2ee65fa12dec630c30eee1873b57f84_81_0.png)

## FIGURE 3-9: Add Reference dialog box

Right-click the DerbyNamesService project and select Add New Item from the menu. From the Add New Item dialog box, select Global Application Class, and click the Add button to add it to the project as shown in Figure 3-10.

![](img/a2ee65fa12dec630c30eee1873b57f84_82_0.png)

## FIGURE 3-10: Add Global.asax dialog box

Find the Application_Start method within the Global.asax file and add the following line of code within the method:

```csharp
RegisterRoutes(RouteTable.Routes);
```

Below the Application_Start method, add the following method:

```csharp
private void RegisterRoutes(RouteCollection routes)
{
    routes.Add(new ServiceRoute("RollerDerby",
        new WebServiceHostFactory(), typeof(DerbyService)));
}
```

The RouteTable class is in the System.Web.Routing namespace. The WebServiceHostFactory and ServiceRoute classes are in the System.ServiceModel.Activation namespace. Add these using statements at the top of the file to resolve the references:

```csharp
using System.Web.Routing;
using System.ServiceModel.Activation;
```
