In this example, the `EmployeeData` class is defined as a data contract, and each of the members within the class is offered as a `DataMember`. If you have a property that is calculated or otherwise shouldn't be passed across the communication wire, you can omit the `DataMember` attribute.

# Specifying the Binding Information

Now that you have created the service contract, data contract, and the service implementation, you must specify the binding information for the service to make it accessible by service consumers or clients. In order for a WCF service to be accessed by the clients, the service must expose at least one endpoint. An endpoint denotes the address, binding, and contract information for the service.

To specify the binding information for the service, open the App.Config file and insert the following code inside the `<system.serviceModel>` tags:

```
```xml
<system.serviceModel>
    <bindings>
        <basicHttpBinding>
            <binding name="BasicHttpBinding_IEmployeeDataService"
                closeTimeout="00:01:00"
                openTimeout="00:01:00" receiveTimeout="00:10:00" sendTimeout="00:01:00"
                allowCookies="false" bypassProxyOnLocal="false"
                hostNameComparisonMode="StrongWildcard"
                maxBufferSize="65536" maxBufferPoolSize="524288"
                maxReceivedMessageSize="65536"
                messageEncoding="Text" textEncoding="utf-8" transferMode="Buffered"
                useDefaultWebProxy="true">
                <readerQuotas maxDepth="32"
                    maxStringContentLength="8192"
                    maxBytesPerRead="4096" maxNameTableCharCount="16384" />
                <security mode="None">
                    <transport clientCredentialType="None" proxyCredentialType="None"
                        realm="" />
                    <message clientCredentialType="UserName" algorithmSuite="Default" />
                </security>
            </binding>
        </basicHttpBinding>
    </bindings>
    <client>
        <endpoint address="http://myserver/MyDataService/Service1.svc"
            binding="basicHttpBinding"
            bindingConfiguration="BasicHttpBinding_IEmployeeDataService"
            contract="IEmployeeDataService"
            name="BasicHttpBinding_IEmployeeDataService" />
    </client>
</system.serviceModel>
```
```

This creates a basicHttpBinding for the example service specifying many additional properties on the binding (such as the openTimeout, receiveTimeout, sending timeout, bufferSize, and maximum message size). Additional configuration on the binding specifies that no security is being used for the transport. The endpoint is defined with an address that represents where the .svc file