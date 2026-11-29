You can just add the standard *udpDiscoveryEndpoint* endpoint and also enable the `<serviceDiscovery>` behavior to enable service discovery in the ad-hoc mode. Here is an example:

```
<configuration>
<system.serviceModel>
<services>
<service name="TestService*"
endpoint binding="wsHttpBinding" contract="ITestService" />
<!-- add a standard UDP discovery endpoint -->
<endpoint name="udpDiscovery" kind="udpDiscoveryEndpoint"/>
</service>
</services>
<behaviors>
<serviceBehaviors>
<behavior name="TestService.MyServiceBehavior">
<!-- To avoid disclosing metadata information, set the value below to false and remove the metadata endpoint above before deployment -->
<serviceMetadata httpGetEnabled="true"/>
<!-- To receive exception details in faults for debugging purposes, set the value below to true. Set to false before deployment to avoid disclosing exception information -->
<serviceDebug IncludeExceptionDetailInFaults="false"/>
</behavior>
</serviceBehaviors>
</behaviors>
</system.serviceModel>
</configuration>
```

Note in the previous code snippet how a new EndPoint has been added to discover the service. Also, the ServiceDiscovery behavior has been added. You can use the DiscoveryClient class to discover your service and invoke one of its methods.

You must create an instance of the DiscoveryClient class and pass UdpDiscoveryEndpoint to the constructor of this class as a parameter to discover the service. Once the endpoint has been discovered, the discovered endpoint address can then be used to invoke the service. The following code snippet illustrates this:

```
using System;
using System.ServiceModel;
using System.ServiceModel.Discovery;
namespace WroxConsoleApplication
{
class Program
{
static void Main(string[] args)
{
DiscoveryClient discoverclient = new DiscoveryClient(new UdpDiscoveryEndpoint());
FindResponse findResponse = discoverclient.Find(new
```