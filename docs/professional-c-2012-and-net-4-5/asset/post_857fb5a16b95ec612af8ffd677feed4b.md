
```
data.RoomReservations.Add(roomReservation);
        data.SaveChanges();
    }
}
public RoomReservation[] GetReservations(DateTime fromTime, DateTime toTime)
{
    using (var data = new RoomReservationContext())
    {
        return (from r in data.RoomReservations
                where r.StartTime > fromTime && r.EndTime < toTime
                select r).ToArray();
    }
}
```

> NOTE Chapter 33, "ADO.NET Entity Framework," gives you the details of the ADO.NET Entity Framework.

## Service Implementation

Now you can step into the implementation of the service. Create a WCF service library named RoomReservationService. By default, this library type contains both the service contract and the service implementation. If the client application just uses metadata information to create a proxy accessing the service, this model is okay to work with. However, if the client might use the contract types directly, it is a better idea to put the contracts in a separate assembly as it was done here. With the first client that is done, a proxy is created from metadata. Later you can see how to create a client to share the contract assembly. Splitting the contracts and implementation is a good preparation for this.

The service class RoomReservationService implements the interface IRoomReservation. The service is implemented just by invoking the appropriate methods of the RoomReservationData class (code file RoomReservation/RoomReservationService/RoomReservationService.cs):

```
using System;
using System.ServiceModel;
using Wrox.ProCSharp.WCF.Contracts;
using Wrox.ProCSharp.WCF.Data;

namespace Wrox.ProCSharp.WCF.Service
{
    [ServiceBehavior(InstanceContextMode = InstanceContextMode.PerCall)]
    public class RoomReservationService : IRoomReservation
    {
        public bool ReserveRoom(RoomReservation roomReservation)
        {
            var data = new RoomReservationData();
            data.RoomReservations.Add(roomReservation);
            return true;
        }

        public RoomReservation[] GetRoomReservations(DateTime fromTime,
            DateTime toTime)
        {
            var data = new RoomReservationData();
            return data.GetReservations(fromTime, toTime);
        }
    }
}
```

Figure 43-2 shows the assemblies created so far and their dependencies. The RoomReservationContracts assembly is used by both RoomReservationData and RoomReservationService.

![](img/9fdff676649c44eb6299d9627f96c2c3_1406_0.png)

FIGURE 43-2

## WCF Service Host and WCF Test Client

The WCF Service Library project template creates an application configuration file named App.config that you need to adapt to the new class and interface names. The service element references the service type RoomReservationService, including the namespace; the contract interface needs to be defined with the endpoint element (configuration file RoomReservation/RoomReservationService/app.config):

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
<system.web>
<compilation debug="true" />
</system.web>
<system.serviceModel>
<services>
<service name="Wrox.ProCSharp.WCF.Service.RoomService">
<endpoint address="" binding="basicHttpBinding"
contract="Wrox.ProCSharp.WCF.Service.IRoomService"
<identity>
<dns value="localhost" />
</identity>
</endpoint>
<endpoint address="mex" binding="mexTcpBinding"
contract="IMetadataExchange" />
<host>
<baseAddresses>
<add baseAddress="http://localhost:8733/Design_Time_Addresses/RoomReservationService/Service1/" />
</baseAddresses>
</host>
</service>
</services>
<behaviors>
<serviceBehaviors>
<serviceMetadata httpGetEnabled="True" httpsGetEnabled="True" />
<serviceDebug includeExceptionDetailInFaults="False" />
</serviceBehaviors>
</behaviors>
</system.serviceModel>
</configuration>
```

> NOTE The service address http://localhost:8733/Design_Time_Addresses has an access control list (ACL) associated with it that enables the interactive user to create a listener port. By default, a nonadministrative user is not allowed to open ports in listening mode. You can view the ACLs with the command-line utility netsh http show urlacl and add urlacls with netsh http add urlacl url=http://+:8080/myUri user=everyone.

Starting this library from Visual Studio 2012 starts the WCF Service Host, which appears as an icon in the notification area of the taskbar. Clicking this icon opens the WCF Service Host window (see Figure 43-3), where you can see the status of the service. The project properties of a WCF library application include the tab WCF options, where you can select whether the WCF service host should be started when running a project from Visual Studio. By default, this option is checked on. Also, with the Debug configuration of the project properties, you can find the command-line argument / client: “WcfTestClient.exe” defined. With this option, the WCF Service Host starts the WCF Test Client (see Figure 43-4), where you can use to test the application. When you double-click an operation, input fields appear on the right side of the application that you can fill to send data to the service.

![](img/9fdff676649c44eb6299d9627f96c2c3_1407_0.png)

FIGURE 43-3

When you click the XML tab, you can see the SOAP messages that have been sent and received.

![](img/9fdff676649c44eb6299d9627f96c2c3_1407_1.png)

FIGURE 43-4

## Custom Service Host

WCF enables services to run in any host. You can create a Windows Forms or Windows Presentation Foundation (WPF) application for peer-to-peer services. Or you can create a Windows service or host the service with Windows Activation Services (WAS) or Internet Information Services (IIS). A console application is also good to demonstrate a simple custom host.

With the service host, you must reference the library RoomReservationService in addition to the assembly System.ServiceModel. The service is started by instantiating and opening an object of type ServiceHost.

This class is defined in the namespace System.ServiceModel. The RoomReservationService class that implements the service is defined in the constructor. Invoking the Open() method starts the listener channel of the service—the service is ready to listen for requests. The Close() method stops the channel. The code snippet also adds a behavior of type ServiceMetadataBehavior. This behavior is added to allow creating a client application by using WSDL (code file RoomReservation/RoomReservationServiceHost/Program.cs).

```
using System;
using System.ServiceModel;
using System.ServiceModel.Description;
using Wrox.ProCSharp.WCF.Service;

namespace Wrox.ProCSharp.WCF.Host
{
    class Program
    {
        internal static ServiceHost myServiceHost = null;

        internal static void StartService()
        {
            try
            {
                myServiceHost = new ServiceHost(typeof(RoomReservationService),
                    new Uri("http://localhost:9000/RoomReservation"));
                myServiceHost.Description.Behaviors.Add(new ServiceMetadataBehavior
                {
                    HttpGetEnabled = true
                });
                myServiceHost.Open();
            }
            catch (AddressAccessDeniedException)
            {
                Console.WriteLine("either start Visual Studio in elevated admin * " +
                    "mode or register the listener port with netsh.exe");
            }
        }

        internal static void StopService()
        {
            if (myServiceHost != null &&
                myServiceHost.State == CommunicationState.Opened)
            {
                myServiceHost.Close();
            }
        }

        static void Main()
        {
            StartService();
            Console.WriteLine("Server is running. Press return to exit");
            Console.ReadLine();
            StopService();
        }
    }
}
```

For the WCF configuration, you can copy the application configuration file created with the service library to the host application. You can edit this configuration file with the WCF Service Configuration Editor (see Figure 43-5).
