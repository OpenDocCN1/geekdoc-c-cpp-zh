
![](img/855329d412afe94041d9d66af91073f1_565_0.png)

### FIGURE 13-6

Keep in mind that your service is only available for as long as that console window is open and active; when you close the console you are stopping the listener for your new service.

## Reviewing the WSDL Document

The preceding console-application code provides an instantiation of the ServiceMetadataBehavior object and defines a uri object for it as well. You can simply type in that address to get at the WSDL file for the service you just built. Therefore, calling http://localhost:8000/calculator from your browser provides the WSDL file shown in Figure 13-7.

![](img/855329d412afe94041d9d66af91073f1_565_1.png)

### FIGURE 13-7

With this WSDL file, you can now consume the service it defines through TCP. Note the following element at the bottom of the document:

```
<wsdl:service name="Calculator">
    <wsdl:port name="NetTcpBinding_ICalculator"
    binding="tns:NetTcpBinding_ICalculator">
    <soap12:address location="net.tcp://localhost:8080/Calculator/" />
    <wsa10:Address>
    <wsa10:Address net.tcp://localhost:8080/Calculator/</wsa10:Address>
    </wsa10:EndpointReference>
    </wsdl:port>
</wsdl:service>
```

This element in the XML document indicates that in order to consume the service, the end user needs to use SOAP 1.2 over TCP. This is presented through the use of the <soap12:address> element in the document. The <wsa10:EndpointReference> is a WS-Addressing endpoint definition.

Using this simple WSDL document, you can now build a consumer that makes use of this interface. Just as important, you have created not only a service that meets the standards for a service, but also a custom host that is communicating via standard protocols.

## BUILDING A WCF CONSUMER

Now that a TCP service is out there, which you built using the WCF framework, the next step is to build a consumer application that uses the simple Calculator service. The consumer sends its request via TCP using SOAP. Using TCP means that the consumption can actually occur with a binary encoding of the SOAP message on the wire, substantially decreasing the size of the payload being transmitted.

This section describes how to consume this service. You have two options at this point: You can open a second instance of Visual Studio 2010 and create a new Windows Forms project to reference your service or you can add a new Windows Forms project to your current solution. For simplicity, this example uses the latter.

The only difference in terms of what is needed as part of adding a reference to the service. If you create your application in a new solution, then in order to add the reference you'll need to have a copy of the service running. To that end, after you add a new solution called ProVB_WCFcalculatorClient you can start the add reference process.

## Adding a Service Reference

Right-click on the project name in the Solution Explorer and select Add Service Reference from the dialog.

After selecting Add Service Reference, you are presented with the dialog shown in Figure 13-8. The selections you make within this dialog, and to some extent what you'll get at the other end, depends on how you've approached creating your project. Let's start with what you need to do if you have your client in a separate solution.

The Add Service Reference dialog asks you for two things: The Service URI (basically a pointer to the WSDL file) and the name you want to give to the reference. The name you provide the reference is the name that will be used for the instantiated object that enables you to interact with the service.

Referring to Figure 13-8, you can see that the name provided for the Address text box is http://localhost:8000/calculator. Remember that this is the location you defined earlier when you built the service. This URI was defined in code directly in the service:

```
Dim sbm As New ServiceMetadataBehavior()
smb.HttpGetEnabled = True
smb.HttpGetUrl = New Uri("http://localhost:8000/calculator")
serviceHost.Description.Behaviors.Add(smb)
```

Manually entering that URL is the difference between having your client in a separate solution and what we are about to do for a client in the same solution. Since in this case you are working with a service within the same solution, you are going to use the Discovery button. The Discovery button has a single option: Services in Solution. Using this button will trigger Visual Studio to look at the current solution, locate any services, and dynamically create a host for that service.

![](img/855329d412afe94041d9d66af91073f1_567_0.png)

### FIGURE 13-8

This is a great feature of Visual Studio 2010, as it recognizes and supports the developer who needs to implement and test a WCF Service. Instead of needing that production URL, which you would need to track, it will simply create a runtime reference. Figure 13-9 illustrates the Add Service Reference dialog after having located the local service using the Discover button.

![](img/855329d412afe94041d9d66af91073f1_567_1.png)

### FIGURE 13-9

The port shown in Figure 13-9 was randomly generated by Visual Studio. Running this code locally, you can expect to see a different port generated.

Notice that by expanding the top-level Calculator node within the Services pane in Figure 13-9, a single interface is exposed, and selecting that interface populates the available operations in the Operations pane.

Rename the service reference to CalculatorService from ServiceReference1 (refer to Figure 13-9). Press the OK button in the Add Service Reference dialog.

Finally, a quick best practices note concerning the address. For this example and as a tester, you will of course have a generated or test URL. When the application is ready to deploy, you want this URI to reflect production. The best practice is to have a custom configuration setting in your app.config (or web.config) file that is updated with the proper address when the application is deployed, and then after the service reference is created, its uri property is updated with the correct value from the application configuration file.

## Reviewing the Reference

You've now added a Service References folder to your project, which contains the proxy details for your Calculator service. This proxy is a collection of files, as shown in Figure 13-10. Note that you'll need to show all the files in order to see the files shown in Figure 13-10.

Digging down into these files, you will find Reference.svcmap and Reference.vb. The other important addition to note is the System.ServiceModel reference, made for you in the References folder.

Looking at the Reference.svcmap file, you can see that it is a simple XML file that provides some information about where the WSDL file is located, as well as the location of the service (referenced through the configuration.svcinfo file):

![](img/855329d412afe94041d9d66af91073f1_568_0.png)

### FIGURE 13-10

```xml
<?xml version="1.0" encoding="utf-8"?>
<ReferenceGroup xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns="http://schemas.microsoft.com/2006/09/wcf/servicemap">
<ClientOptions>
<GenerateAsynchronousMethods>false</GenerateAsynchronousMethods>
<EnableDataBinding>true</EnableDataBinding>
<IncludeFaults>false</IncludeFaults>
<ImportXmlTypes>false</ImportXmlTypes>
<GenerateInternalTypes>false</GenerateInternalTypes>
<GenerateMessageContracts>false</GenerateMessageContracts>
<NestedNamespaces />
<CollectionTypes />
<GenerateSerializableTypes>true</GenerateSerializableTypes>
<Serializer>Auto</Serializer>
<UseSerializerForFaults>false</UseSerializerForFaults>
<ReferenceAllAssemblies>true</ReferenceAllAssemblies>
<ReferencedDataContractTypes />
<ServiceContractMappings />
</ClientOptions>
<MetadataSources>
    <MetadataSource Address="http://localhost:8732/Design_Time_Addresses/
        ProVb_WCF_CalculatorLibrary/Service1/mex/"
        Protocol="mex" SourceId="1" />
    </MetadataSources>
    <Metadata>
    <MetadataFile FileName="service.wsdl" MetadataType="wsdl"
        ID="49d4f05c-852-41a6-9fe0-7301fd6b9b72" SourceId="1"
        SourceUrl="http://localhost:8732/Design_Time_Addresses/"
        ProVb_WCF_CalculatorLibrary/Service1/mex" />
    <MetadataFile FileName="service.xsd" MetadataType="Schema"
        ID="1d793301-16af-49c1-ac6-b09937546" SourceId="1"
        SourceUrl="http://localhost:8732/Design_Time_Addresses/"
        ProVb_WCF_CalculatorLibrary/Service1/mex" />
    <MetadataFile FileName="service.xsd" MetadataType="Schema"
        ID="669f6ed8-5375-4987-8922-bc919d0d492" SourceId="1"
        SourceUrl="http://localhost:8732/Design_Time_Addresses/"
        ProVb_WCF_CalculatorLibrary/Service1/mex" />
    </Metadata>
    <Extensions>
    <ExtensionFile FileName="configuration91.svcinfo" Name="configuration91.svcinfo" />
    <ExtensionFile FileName="configuration.svcinfo" Name="configuration.svcinfo" />
    </Extensions>
    </ReferenceGroup>
```

Code snippet from Reference.svcmap

This file provides the capability to later update the reference to the service if needed, due to a change in the service interface. You can see this capability by right-clicking on the CalculatorService reference; an Update Service Reference option appears in the provided menu.

The other file in the reference collection of files, the Reference.vb file, is your proxy to interact with the service. This file is presented here:

- Option Strict On
- Option Explicit On
- Namespace CalculatorService

```
<System.CodeDom.Compiler.GeneratedCodeAttribute("System.ServiceModel", "4.0.0.0") _
    System.ServiceModel.ServiceContractAttribute() _
    Public Interface ICalculator
<System.ServiceModel.OperationContractAttribute(
    Action:="http://tempuri.org/Calculator/Add",
    ReplyAction:="http://tempuri.org/Calculator/AddResponse") _
    Function Add(ByVal a As Integer, ByVal b As Integer) As Integer
<System.ServiceModel.OperationContractAttribute(
    Action:="http://tempuri.org/Calculator/Subtract",
    ReplyAction:="http://tempuri.org/Calculator/SubtractResponse") _
    Function Subtract(ByVal a As Integer, ByVal b As Integer) As Integer
<System.ServiceModel.OperationContractAttribute(
    Action:="http://tempuri.org/Calculator/Multiply",
    ReplyAction:="http://tempuri.org/Calculator/MultiplyResponse") _
    Function Multiply(ByVal a As Integer, ByVal b As Integer) As Integer
<System.ServiceModel.OperationContractAttribute(
    Action:="http://tempuri.org/Calculator/Divide",
    ReplyAction:="http://tempuri.org/Calculator/DivideResponse") _
    Function Divide(ByVal a As Integer, ByVal b As Integer) As Integer
```
