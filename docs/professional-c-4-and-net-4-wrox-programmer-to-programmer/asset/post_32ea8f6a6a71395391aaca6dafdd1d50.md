
To abort the service host, you can invoke the `Abort()` method of the `ServiceHost` class. To get the current state of the service, the state property returns a value defined by the `CommunicationState` enumeration. Possible values are `Created`, `Opening`, `Opened`, `Closing`, `Closed`, and `Faulted`.

> If you start the service from within a Windows Forms or WPF application and the service code invokes methods of Windows controls, you must be sure that only the control's creator thread is allowed to access the methods and properties of the control. With WCF, this behavior can be achieved easily by setting the `UseSynchronizationContext` property of the attribute `[ServiceBehavior]`.

## WAS Hosting

With WAS (Windows Activation Services) hosting, you get the features from the WAS worker process such as automatic activation of the service, health monitoring, and process recycling.

To use WAS hosting, you just need to create a web site and a .svc file with the `ServiceHost` declaration that includes the language and the name of the service class. The code shown here is using the class `Service1`. In addition, you must specify the file that contains the service class. This class is implemented in the same way that you saw earlier when defining a WCF service library.

```
<%@ServiceHost language="C#" Service="Service1" CodeBehind="Service1.svc.cs" %>
```

If you use a WCF service library that should be available from WAS hosting, you can create a .svc file that just contains a reference to the class:

```
<%@ ServiceHost Service="Wrox.ProCSharp.WCF.Services.RoomReservationService" %>
```

Since the introduction of Windows Vista and Windows Server 2008, WAS allows defining .NET TCP and Message Queue bindings. If you are using the previous edition, IIS 6 or IIS 5.1, which is available with Windows Server 2003 and Windows XP, activation from a .svc file can be done only with an HTTP binding.

> You can also add a WCF service to Enterprise Service components. This is discussed in Chapter 51.

## Preconfigured Host Classes

To reduce the configuration necessities, WCF also offers some hosting classes with preconfigured bindings. One example is located in the assembly `System.ServiceModel.Web` in the namespace `System.ServiceModel.Web` with the class `WebServiceHost`. This class creates a default endpoint for HTTP and HTTPS base addresses if a default endpoint is not configured with the `webHttpBinding`. Also, this class adds the `WebHttpBehavior` if another behavior is not defined. With this behavior, simple HTTP `GET` and `POST`, `PUT`, `DELETE` (with the `WebInvoke` attribute) operations can be done without additional setup.

```
Uri baseAddress = new Uri("http://localhost:8000/RoomReservationService");
var host = new WebServiceHost(typeof(RoomReservationService), baseAddress);
host.Open();

Console.WriteLine("service running");
Console.WriteLine("Press return to exit...");
Console.ReadLine();

if (host.State == CommunicationState.Opened)
    host.Close();
```

To use a simple HTTP GET request to receive the reservations, the method GetRoomReservation needs a WebGet attribute to map the method parameters to the input from the GET request. In the following code, a UriTemplate is defined that requires Reservations to be added to the base address followed by From and To parameters. The From and To parameters in turn are mapped to the fromDate and toDate variables.

```
[WebGet(UriTemplate="Reservations?From={fromDate}&To={toDate}")]
public RoomReservation[] GetReservations(DateTime fromDate, DateTime toDate)
{
    var data = new RoomReservationData();
    return data.GetReservations(fromDate, toDate);
}
code snippet RoomReservationService/RoomReservationService.cs
```

Now the service can be invoked with a simple request as shown. All the reservations for the specified time frame are returned.

http://localhost:8000/RoomReservation/Reservations?From=2010/1/1&To=2010/8/1

## CLIENTS

A client application needs a proxy to access a service. There are three ways to create a proxy for the client:

- Visual Studio Add Service Reference — This utility creates a proxy class from the metadata of the service.
- ServiceModel Metadata Utility tool (Svcutil.exe) — You can create a proxy class with the Svcutil utility. This utility reads metadata from the service to create the proxy class.
- ChannelFactory class — This class is used by the proxy generated from Svcutil; however, it can also be used to create a proxy programmatically.

Adding a service reference from Visual Studio requires accessing a WSDL document. The WSDL document is created by a MEX endpoint that needs to be configured with the service. With the following configuration, the endpoint with the relative address mex uses the mexHttpBinding and implements the contract IMetadataExchange. To access the metadata with an HTTP GET request, the behaviorConfiguration MexServiceBehavior is configured.

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
<system.serviceModel>
<services>
<service behaviorConfiguration="MexServiceBehavior" name="Wrox.ProCSharp.WCF.BookingService">
<endpoint address="mex" binding="mexHttpBinding" contract="IMetadataExchange" />
<endpoint address="" binding="wsHttpBinding" contract="IMetadataExchange" />
<host>
<baseAddresses>
<add baseAddress="http://localhost:8732/Design_Time_Addresses/RoomReservationService/" />
</baseAddresses>
</host>
</service>
</services>
<behaviors>
<serviceBehaviors>
<behavior name="MexServiceBehavior">
<!-- To avoid disclosing metadata information,
set the value below to false and remove the metadata endpoint above before deployment -->
<serviceMetadata httpGetEnabled="True"/>
</behavior>
</serviceBehaviors>
</behaviors>
</system.serviceModel>
</configuration>
```

Similar to the Add service reference from Visual Studio, the Svcutil utility needs metadata to create the proxy class. The Svcutil utility can create a proxy from the MEX metadata endpoint, the metadata of the assembly, or WSDL and XSD documentation:

```
svcutil http://localhost:8080/RoomReservation?wsdl /language:C# /out:proxy.cs
svcutil CourseRegistration.dll
svcutil CourseRegistration.wsdl courseRegistration.xsd
```

After the proxy class is generated, it just needs to be instantiated from the client code, the methods need to be called, and finally the Close() method must be invoked:

```
var client = new RoomServiceClient();
client.GetAvailableRooms(roomReservation);
client.Close();
```

The generated proxy class derives from the base class ClientBase<TChannel> that wraps the Channel Factory<TChannel> class. Instead of using a generated proxy class, you can use the ChannelFactory<TChannel> class directly. The constructor requires the binding and endpoint address; next, you can create the channel and invoke methods as defined by the service contract. Finally, the factory must be closed:

```
var binding = new WSHttpBinding();
var address = new EndpointAddress("http://localhost:8080/RoomService");
var factory = new ChannelFactory<ISTateService>(binding, address);
IRoomService channel = factory.CreateChannel();
channel.ReserveRoom(roomReservation);
// ...
factory.Close();
```

The ChannelFactory<TChannel> class has several properties and methods, as shown in the following table.

| CHANNELFACTORY MEMBERS | DESCRIPTION |
| :--- | :--- |
| Credentials | Credentials is a read-only property to access the ClientCredentials object that is assigned to the channel for authentication with the service. The credentials can be set with the endpoint. |
| Endpoint | Endpoint is a read-only property to access the ServiceEndpoint that is associated with the channel. The endpoint can be assigned in the constructor. |
| State | The State property is of type CommunicationState and returns the current state of the channel. CommunicationState is an enumeration with the values Created, Opening, Opened, Closing, Closed, and Faulted. |
| Open() | The Open() method is used to open the channel. |
| Close() | The Close() method closes the channel. |
| Opening Opened Closing Closed Faulted | You can assign event handlers to get informed about state changes of the channel. Events are fired before and after the channel is opened, before and after the channel is closed, and in case of a fault. |
