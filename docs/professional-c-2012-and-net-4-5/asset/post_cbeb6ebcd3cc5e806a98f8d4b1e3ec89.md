
## Features of Standard Bindings

Depending on the binding, different features are supported. The bindings starting with WS are platform-independent, supporting web services specifications. Bindings that start with the name Net use binary formatting for high-performance communication between .NET applications. The new NetHttpBinding changes the naming conventions because it does not require .NET applications on both sides of the wire it's based on the Web Socket standard.

Other features are support of sessions, reliable sessions, transactions, and duplex communication; the following table lists the bindings supporting these features.

| FEATURE | BINDING |
|---|---|
| Sessions | WSHttpBinding, WSDualHttpBinding, WSFederationHttpBinding, NetTcpBinding, NetNamedPipeBinding |
| Reliable Sessions | WSHttpBinding, WSDualHttpBinding, WSFederationHttpBinding, NetTcpBinding |
| Transactions | WSHttpBinding, WSDualHttpBinding, WSFederationHttpBinding, NetTcpBinding, NetNamedPipeBinding, NetMsmqBinding, MsmqIntegrationBinding |
| Duplex Communication | WSDualHttpBinding, NetTcpBinding, NetNamedPipeBinding, NetPeerTcpBinding |

Along with defining the binding, the service must define an endpoint. The endpoint is dependent on the contract, the address of the service, and the binding. In the following code sample, a ServiceHost object is instantiated, and the address is http://localhost:8080/RoomReservation, a WSHttpBinding instance, and the contract are added to an endpoint of the service:

```
static ServiceHost host;
static void StartService()
{
    var baseAddress = new Uri("http://localhost:8080/RoomReservation*");
    host = new ServiceHost(typeof(RoomReservationService));
    var binding1 = new WSHttpBinding();
    host.AddServiceEndpoint(typeof(IRoomService), binding1, baseAddress);
    host.Open();
}
```

In addition to defining the binding programmatically, you can define it with the application configuration file. The configuration for WCF is placed inside the element <system.serviceModel>. The <service> element defines the services offered. Similarly, as you've seen in the code, the service needs an endpoint, and the endpoint contains address, binding, and contract information. The default binding configuration of wsHttpBinding is modified with the bindingConfiguration XML attribute that references the binding configuration wsHttpConfig1. This is the binding configuration you can find inside the <bindings> section, which is used to change the wsHttpBinding configuration to enable reliableSession:

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <system.serviceModel>
    <services>
      <service name="Wrox.ProCSharp.WCF.RoomReservationService">
        <endpoint address="http://localhost:8080/RoomReservation*"
                  contract="Wrox.ProCSharp.WCF.IRoomService"
                  binding="wsHttpBinding" bindingConfiguration="wsHttpBinding" />
</service>
</services>
<bindings>
<webHttpBinding>
<binding name="webHttpBinding">
<reliableSession enabled="true" />
</binding>
</webHttpBinding>
</bindings>
<system.serviceModel>
</configuration>
```

## Web Socket

WebSocket is a new communication protocol based on TCP. The HTTP protocol is stateless. With HTTP the server can close the connection every time it answers the request. If a client wants to receive ongoing information from the server, this always had some issues with the HTTP protocol.

Because the HTTP connection is kept, one way to deal with this would be to have a service running on the client, and the server connects to the client and sends responses. If a firewall is between the client and the server, this usually doesn't work because the firewall blocks incoming requests.

Another way to deal with this is to use another protocol than the HTTP protocol. The connection can stay alive. The issue with other protocols is that the port needs to be opened with the firewall. Firewalls are always an issue, but they are needed to keep the bad folks out.

The way such a scenario was usually done is by instantiating the request every time from the client. The client polls the server to ask if there's something new. This works but has the disadvantage that either the client asks too many times for news when there is none and thus increases the network traffic, or the client does get old information.

A new solution for this scenario is the WebSocket protocol. This protocol is defined by the W3C (http://www.w3.org/TR/websockets) and starts with an HTTP request. Starting from an HTTP request from the client, the firewall usually allows the request. The client starts with a GET request with Upgrade: websocket Connection: Upgrade in the HTTP header, along with the WebSocket version and security information. If the server supports the WebSocket protocol, the server answers with an upgrade and switches from HTTP to the WebSocket protocol.

With WCF the two bindings new with .NET 4.5 support the WebSocket protocol: netHttpBinding, and netHttpsBinding.

Now get into a sample to make use of the WebSocket protocol. Start with an empty web application used to host the service.

The default binding for the HTTP protocol is the basicHttpBinding as you've seen earlier. This can be changed defining the protocolMapping to specify the netHttpBinding as shown. This way it's not necessary to configure the service element to match the contract, binding, and address to an endpoint. With the configuration, serviceMetadata is enabled to allow the client referencing the service with the Add Service Reference dialog (configuration file WebSocketServiceSample.web.config).

```
<system.serviceModel>
<protocolMapping>
<remove scheme="http" />
<add scheme="http" binding="netHttpBinding" />
<remove scheme="https" />
<add scheme="https" binding="netHttpsBinding" />
</protocolMapping>
<behaviors>
<serviceBehaviors>
<behavior name="">
<serviceMetadata httpGetEnabled="true" httpsGetEnabled="true" />
<serviceDebug includeExceptionDetailInFaults="false" />
</service>
</services>
<behaviors>
<serviceHostingEnvironment aspNetCompatibilityEnabled="true"
    multipleSiteBindingsEnabled="true" />
</system.serviceModel>
```

The service contract is defined by the interfaces IDemoService and IDemoCallback (code file WebSocketsSample/IDemoService.cs). IDemoService is the service interface that defines the method StartSendingMessages. The client invokes the method StartSendingMessages to start the process that the service can return messages to the client. The client therefore needs to implement the interface IDemoCallback. This interface is invoked by the server and implemented by the client.

The methods of the interfaces are defined to return Task. With this the service can easily make use of asynchronous features, but this doesn’t go through to the contract. Defining the methods asynchronously is independent of the WSDL generated.

```
using System.ServiceModel;
using System.Threading.Tasks;

namespace WebSocketsSample
{
    [ServiceContract]
    public interface IDemoCallback
    {
        [OperationContract(IsOneWay = true)]
        Task SendMessage(string message);
    }

    [ServiceContract(CallbackContract = typeof(IDemoCallback))]
    public interface IDemoService
    {
        [OperationContract]
        Task StartSendingMessages();
    }
}
```

The implementation of the service is done in the DemoService class (code file WebSocketsSample/DemoService.cs). Within StartSendingMessages, the callback interface to go back to the client is retrieved with OperationContext.Current.GetCallbackChannel<IDemoCallback>(). When the client invokes the method, it returns immediately as soon as the first time the SendMessage method is invoked. The thread is not blocked until the SendMessage method completes. With await a task just comes back to the StartSendingMessages when the SendMessage is completed. Then a delay of 1 second is done before the client receives another message. In case the communication channel is closed the while loop exits.

```
using System.ServiceModel;
using System.ServiceModel.Channels;
using System.Threading.Tasks;

namespace WebSocketsSample
{
    public class DemoService : IDemoService
    {
        public async Task StartSendingMessages()
        {
            IDemoCallback callback =
                OperationContext.Current.GetCallbackChannel<IDemoCallback>();
            int loop = 0;
            while ((callback as IChannel).State == CommunicationState.Opened)
```
