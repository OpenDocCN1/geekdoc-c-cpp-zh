```
Private Sub svc2_HelloWorldCompleted(ByVal sender As Object,
ByVal e As ServiceReference2.HelloWorldCompletedEventArgs)
Handles svc2.HelloWorldCompleted
MessageBox.Show(e.Result)
End Sub
End Class
```

Code snippet from MainPage.xaml

This appears to be exactly the same as the ASMX Web service, but this is only an appearance of similarities. The way the code is actually executed is in fact much different because of the way in which WCF binds to the Web service. You can see where it defines this in the ServiceReferences.ClientConfig:

```
<configuration>
<system.serviceModel>
<bindings>
<basicHttpBinding>
<binding name="WebService1Soap" maxBufferSize="2147483647"
maxReceivedMessageSize="2147483647">
<security mode="None" />
</binding>
</basicHttpBinding>
<basicHttpBinding>
<customBinding>
<binding name="CustomBinding_Service1">
<binaryMessageEncoding />
<httpTransport maxReceivedMessageSize="2147483647"
maxBufferSize="2147483647" />
</binding>
</customBinding>
</bindings>
<client>
<endpoint address="http://localhost:38588/WebService1.asmx"
binding="basicHttpBinding"
bindingConfiguration="WebService1Soap"
contract="WebServiceReference.WebService1Soap"
name="WebService1Soap" />
<endpoint address="http://localhost:38588/Service1.svc"
binding="customBinding"
bindingConfiguration="CustomBinding_Service1"
contract="ServiceReference2.Service1"
name="CustomBinding_Service1" />
</client>
</system.serviceModel>
</configuration>
```

Code snippet from ServiceReferences.ClientConfig

Unlike the basicHttpBinding that the ASMX service assigned to its endpoint, WCF-based services bind using a customBinding. The customBinding is actually defined slightly above the endpoints, and you can see that it is defined to use binaryMessageEncoding. This is what tells Silverlight to use binary messaging to communicate with the Web service, but this only half the story; this binding is also defined in the web.config, as shown here:

```
<configuration>
<system.web>
<compilation debug="true" strict="false" explicit="true" targetFramework="4.0" />
<system.webServer>
<modules runAllManagedModulesForAllRequests="true" />
</system.webServer>
</configuration>
```