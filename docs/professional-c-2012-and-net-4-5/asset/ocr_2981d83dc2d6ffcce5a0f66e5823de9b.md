```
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
```

# Using a Router for Failover

More interesting than the hosting code is the configuration (configuration file Router/App.config) of the router. The router acts as a server to the client application and as a client to the service. So both parts need to be configured. The configuration as shown here offers the `wsHttpBinding` as a server part and uses the `wsHttpBinding` as a client to connect to the service. The service endpoint needs to specify the contract that is used with the endpoint. With the request-reply operations offered by the service, the contract is defined by the `IRequestReplyRouter` interface.

```
<system.serviceModel>
    <services>
        <service behaviorConfiguration="routingData"
            name="System.ServiceModel.Routing.RoutingService">
            <endpoint address="" binding="wsHttpBinding"
                name="reqReplyEndpoint"
                contract="System.ServiceModel.Routing.IRequestReplyRouter" />
            <endpoint address="mex" binding="mexHttpBinding"
                contract="IMetadataExchange" />
        </host>
        <baseAddresses>
            <add baseAddress="http://localhost:8000/RoutingDemo/router/*" />
        </baseAddresses>
    </host>
</services>
</system.serviceModel>
```