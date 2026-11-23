
```xml
<service name="Wrox.ProCSharp.WCF.MessageService">
    <endpoint contract="Wrox.ProCSharp.WCF.IMyMessage"
              binding="wsDualHttpBinding" />
    <host>
        <baseAddresses>
            <add baseAddress="http://localhost:8733/Service1" />
        </baseAddresses>
    </host>
</service>
</system.serviceModel>
</configuration>
```

## Client Application for Duplex Communication

With the client application, the callback contract must be implemented as shown here with the class ClientCallback that implements the interface IMyMessageCallback (code file DuplexCommunication/MessageClient/Program.cs):

```csharp
class ClientCallback : IMyMessageCallback
{
    public void OnCallback(string message)
    {
        Console.WriteLine("message from the server: {0}", message);
    }
}
```

With a duplex channel, you cannot use the ChannelFactory to initiate the connection to the service as was done previously. To create a duplex channel, you can use the DuplexChannelFactory class. This class has a constructor with one more parameter in addition to the binding and address configuration. This parameter specifies an InstanceContext that wraps one instance of the ClientCallback class. When passing this instance to the factory, the service can invoke the object across the channel. The client just needs to keep the connection open. If the connection is closed, the service cannot send messages across it.

```csharp
private async static void DuplexSample()
{
    var binding = new WSDualHttpBinding();
    var address = new EndpointAddress("http://localhost:8733/Service1");
    var clientCallback = new ClientCallback();
    var context = new InstanceContext(clientCallback);
    var factory = new DuplexChannelFactory<IMyMessage>(context, binding,
        address);
    IMyMessage messageChannel = factory.CreateChannel();
    await Task.Run(() => messageChannel.MessageToServer("From the client"));
}
```

Duplex communication is achieved by starting the service host and the client application.

## ROUTING

Using the SOAP protocol has some advantages to HTTP GET requests with REST. One of the advanced features that can be done with SOAP is routing. With routing, the client does not directly address the service, but a router in between that forwards the request.

There are different scenarios to use this feature. One is for failover (see Figure 43-10). If the service cannot be reached or returns in an error, the router calls the service on a different host. This is abstracted from the client; the client just receives a result.

![](img/9fdff676649c44eb6299d9627f96c2c3_1434_0.png)

### FIGURE 43-10

Routing can also be used to change the communication protocol (see Figure 43-11). The client can use the HTTP protocol to call a request and sends this to the router. The router acts as a client with the net.tcp protocol and calls a service forwarding the message.

![](img/9fdff676649c44eb6299d9627f96c2c3_1434_1.png)

### FIGURE 43-11

Using routing for scalability is another scenario (see Figure 43-12). Depending on a field of the message header or also information from the message content, the router can decide to forward a request to one or the other server. Requests from customers that start with the letter A–F go to the first server, G–N to the second one, and O–Z to the third.

![](img/9fdff676649c44eb6299d9627f96c2c3_1434_2.png)

### FIGURE 43-12

### Sample Application

With the routing sample application, a simple service contract is defined where the caller can invoke the GetData operation from the IDemoService interface (code file RoutingSample/DemoService/IDemoService.cs):

```csharp
using System.ServiceModel;

namespace Wrox.ProCSharp.NCF
{
    [ServiceContract(Namespace="http://www.cninnovation.com/Services/2012\"")]
    public interface IDemoService
    {
        [OperationContract]
        string GetData(string value);
    }
}
```

The implementation of the service (code file RoutingSample/DemoService/DemoService.cs) just returns a message with the GetData method. The message contains the information received along a server-side string that is initialized by the host. This way you can see the host that returned the call to the client.

```csharp
using System;

namespace Wrox.ProCSharp.WCF
{
    public class DemoService : IDemoService
    {
        public static string Server { get; set; }

        public string GetData(string value)
        {
            string message = string.Format("Message from {0}, You entered: {1}",
                Server, value);
            Console.WriteLine(message);
            return message;
        }
    }
}
```

Two sample hosts just create a ServiceHost instance and open it to start the listener. Each of the hosts defined assigns a different value to the Server property of the DemoService.

### Routing Interfaces

For routing, WCF defines the interfaces ISimplexDatagramRouter, ISimplexSessionRouter, IRequestReplyRouter, and IDuplexSessionRouter. Depending on the service contract, different interfaces can be used. ISimplexDatagramRouter can be used with operations that have the OperationContract with IsOneWay set to true. With ISimplexDatagramRouter, sessions are optional. ISimplexSessionRouter can be used for one-way messages like ISimplexDatagramRouter, but here sessions are mandatory. IRequestReplyRouter is used for the most common scenario, messages with request and response. With duplex communications (for example, with the WsDualHttpBinding used earlier), the interface IDuplexSessionRouter is used.

Depending on the message pattern used, a custom router needs to implement the corresponding router interface.

### WCF Routing Service

Instead of creating a custom router, the RouterService from the namespace System.ServiceModel.Routing can be used. This class implements all the routing interfaces and thus can be used with all the message patterns. It can be hosted just like any other service (code file RoutingSample/Router/Program.cs). In the StartService method, a new ServiceHost is instantiated passing the RoutingService type. This is just like the other hosts you've seen before.

```csharp
using System;
using System.ServiceModel;
using System.ServiceModel.Routing;

namespace Router
{
    class Program
    {
        internal static ServiceHost routerHost = null;

        static void Main()
        {
            StartService();

            Console.WriteLine("Router is running. Press return to exit");
            Console.ReadLine();
            StopService();
        }
        internal static void StartService()
        {
            try
            {
                routerHost = new ServiceHost(typeof(RoutingService));
                routerHost.Faulted += myServiceHost_Faulted;
                routerHost.Open();
            }
            catch (AddressAccessDeniedException)
            {
                Console.WriteLine("either start Visual Studio in elevated admin " +
                    "mode or register the listener port with netsh.exe");
            }
        }
        static void myServiceHost_Faulted(object sender, EventArgs e)
        {
            Console.WriteLine("router faulted");
        }
        internal static void StopService()
        {
            if (routerHost != null && routerHost.State == CommunicationState.Opened)
                routerHost.Close();
        }
    }
}
```

### Using a Router for Failover

More interesting than the hosting code is the configuration (configuration file Router/App.config) of the router. The router acts as a server to the client application and as a client to the service. So both parts need to be configured. The configuration as shown here offers the `wsHttpBinding` as a server part and uses the `wsHttpBinding` as a client to connect to the service. The service endpoint needs to specify the contract that is used with the endpoint. With the request-reply operations offered by the service, the contract is defined by the `IRequestReplyRouter` interface.

```xml
<system.serviceModel>
    <services>
        <service behaviorConfiguration="routingData"
            name="System.ServiceModel.Routing.RoutingService">
            <endpoint address="" binding="wsHttpBinding"
                name="reqReplyEndpoint"
                contract="System.ServiceModel.Routing.IRequestReplyRouter" />
            <endpoint address="mex" binding="mexHttpBinding"
                contract="IMetadataExchange" />
            <host>
                <baseAddresses>
                    <add baseAddress="http://localhost:8000/RoutingDemo/router/*" />
                </baseAddresses>
            </host>
        </service>
    </services>
</system.serviceModel>
```
