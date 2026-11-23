This is about as basic as you can get for a Web service — a simple HelloWorld function that returns a string. The next step is to reference the Web service from your Silverlight application. Right-click the Silverlight project and select Add Service Reference. The Add Service Reference dialog shown in Figure 20-2 will appear.

Build your project then, click the Discover button on the right side. When it finds the Web service you just created, click OK. Once you have done this, your Silverlight project will now contain a reference to your service, as well as a new file called ServiceReferences.ClientConfig that contains similar code:

![](bbox=[0.56, 0.08, 0.93, 0.325])

```
<configuration>:
  <system.serviceModel>
    <bindings>
      <basicHttpBinding>
        <binding name="WebService1Soap" maxBufferSize="2147483647"
          maxReceivedMessageSize="2147483647">
          <security mode="None" />
        </binding>
      </basicHttpBinding>
    </bindings>
    <client>
      <endpoint address="http://localhost:38588/WebService1.asmx*"
        binding="basicHttpBinding"
        bindingConfiguration="WebService1Soap"
        contract="ServiceReference1.WebService1Soap"
        name="WebService1Soap" />
    </client>
  </system.serviceModel>
</configuration>
```

This file is added when using most of the various Web services. As shown in the code, it defines the endpoint address as your local test Web server. When moving a Silverlight application from development to production, you need to change that property to point to your production address.

In addition, when creating a Web service reference, Visual Studio auto-generates a proxy class to make calling the Web service much easier. In this example it is called WebService1SoapClient and you can reference it by ServiceReference1.WebService1SoapClient. This works the same as adding Web services to other project types except that it generates a function called <functionName>Async for every function that is exposed in the Web service, as well as an event called <functionName>Completed. This event is where you will receive the results from the Web service function call.

To call that from the Silverlight application, open the code view of the MainPage.xaml and create the following code:

```
Private WithEvents svc As New ServiceReference1.WebService1SoapClient
Private Sub MainPage_Loaded(ByVal sender As Object,
  ByVal e As System.Windows.RoutedEventArgs) Handles Me.Loaded
  TestSoapCall()
End Sub
Private Sub TestSoapCall()
  svc.HelloWorldAsync()
End Sub
Private Sub svc_HelloWorldCompleted(ByVal sender As Object,
```