

```
serviceHost.Close();
}
}
}
```

您可以参考本书第9章中的示例，了解配置WCF 4.0版本之前所需的长形式配置设置示例。

客户端消费配置也已大大简化，以下项目是唯一必要的配置：

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
<system.serviceModel>
<behaviors>
<serviceBehaviors>
<behavior>
<serviceMetadata httpGetEnabled = "true"/>
</behavior>
</serviceBehaviors>
</behaviors>
</system.serviceModel>
</configuration>
```

这使用默认配置配置了所有内容，默认配置使用BasicHttpBinding。如果您需要进行进一步配置，或使用更安全的绑定协议（例如wsHttpBinding），只需在配置中添加额外的protocolMapping代码，类似于以下内容：

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
<system.serviceModel>
<behaviors>
<serviceBehaviors>
<behavior>
<serviceMetadata httpGetEnabled = "true"/>
</behavior>
</serviceBehaviors>
</behaviors>
<protocolMapping>
<add binding="wsHttpBinding" scheme = "http"/>
</protocolMapping>
</system.serviceModel>
</configuration>
```

## 标准终结点

标准终结点是.NET框架提供的项目，可用于更快地为常见应用程序功能配置标准终结点。表13-1显示了WCF 4.0的标准终结点。

## 表13-1：WCF 4.0中的标准终结点

| 标准终结点 | 用途 |
|---|---|
| announcementEndpoint | 此终结点具有固定协议。只需指定绑定和地址。 |
| discoveryEndpoint | 此终结点用于设置WCF发现消息。 |
| mexEndpoint | 此终结点用于允许服务的元数据交换。 |
| workflowControlEndpoint | 此终结点用于允许对Windows Workflow Foundation实例调用控制操作。 |
| webHttpEndpoint | 此终结点自动为带有webHttpBehavior的应用程序添加固定的webHttpBinding。 |
| webScriptEndpoint | 此终结点设置WCF服务，以允许从支持Ajax的Web应用程序进行调用。 |
| udpAnnouncementEndpoint | 此终结点用于通过用户数据报协议(UDP)绑定发送公告。 |
| udpDiscoveryEndpoint | 此终结点用于通过UDP绑定发送发现消息。 |

您可以通过在`<configuration>`元素中使用终结点名称引用表13-1中显示的任何终结点。以下是示例：

```
<configuration>
<system.serviceModel>
<services>
<service name="WroxService">
<endpoint kind="basicHttpBinding" contract="MyService"/>
<endpoint kind="mexEndpoint" address="mex" />
</service>
</services>
</system.serviceModel>
</configuration>
```

## 发现

有两种操作模式：

- 临时模式 — 在这种模式下，没有集中式服务器，所有服务公告和客户端请求都以多播方式发送。

- 托管模式 — 在这种模式下，您有一个集中式服务器。此类服务器称为发现代理，服务在其中集中发布，需要消费这些已发布服务的客户端连接到它以检索必要信息。

您只需添加标准*udpDiscoveryEndpoint*终结点，并启用`<serviceDiscovery>`行为，即可在临时模式下启用服务发现。以下是示例：

```
<configuration>
<system.serviceModel>
<services>
<service name="TestService">
<endpoint binding="wsHttpBinding" contract="ITestService" />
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

请注意在前面的代码片段中，已添加一个新终结点来发现服务。此外，已添加ServiceDiscovery行为。您可以使用DiscoveryClient类来发现服务并调用其方法之一。

您必须创建DiscoveryClient类的实例，并将UdpDiscoveryEndpoint作为参数传递给此类的构造函数以发现服务。一旦发现了终结点，就可以使用发现的终结点地址来调用服务。以下代码片段说明了这一点：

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
FindResponse findResponse = discoverclient.Find(new FindCriteria(typeof(ITestService)));
EndpointAddress endpointAddress =
findResponse.Endpoints[0].Address;
MyServiceClient serviceClient = new MyServiceClient(new WSHttpBinding(), endpointAddress);
Console.WriteLine(serviceClient.DisplayMessage());

}
}
```

WCF 4.0还允许您配置服务在启动时立即公告其终结点。以下是如何配置服务在启动时公告终结点：

```
<configuration>
<system.serviceModel>
<services>
<service name="TestService">
<endpoint binding="wsHttpBinding" contract="ITestService"/>
<endpoint kind="udpDiscoveryEndpoint"/>
</service>
</services>
<behaviors>
<serviceBehaviors>
<behavior>
<serviceDiscovery>
<announcementEndpoints>
<endpoint kind="udpAnnouncementEndpoint"/>
</announcementEndpoints>
</serviceDiscovery>
</behavior>
</serviceBehaviors>
</behaviors>
</system.serviceModel>
</configuration>
```

## REST改进

WCF 4.0提供了对REST功能的改进支持。您现在可以使用自动帮助页面，该页面描述了服务消费者或客户端可用的REST服务。此功能默认开启，但您也可以手动配置该属性，如以下代码清单所示：

```
<configuration>
<system.serviceModel>
<serviceHostingEnvironment aspNetCompatibilityEnabled="true" />
<behaviors>
<endpointBehaviors>
<behavior>
<webHttp helpEnabled="true" />
</behavior>
</endpointBehaviors>
</behaviors>
</system.serviceModel>
</configuration>
```

```
<services>
    <service name="WroxSampleWCFService">
        <endpoint behaviorConfiguration="WroxTestHelpBehavior"
                  binding="webHttpBinding"
                  contract="WroxSampleWCFService" />
    </service>
</services>
</system.serviceModel>
</configuration>
```

WCF 4.0还支持使用AspNetCacheProfile属性进行HTTP缓存。请注意，AspNetCacheProfile支持实际上使用标准ASP.NET输出缓存机制为您的WCF服务提供缓存功能。

要使用此属性，应添加对System.ServiceModel.Web.Caching命名空间的引用。您可以在WebGet操作中应用此属性，并指定所需的缓存持续时间。以下代码片段可用于服务协定方法中以利用此功能：

```
using System.ServiceModel.Web.Caching;
[OperationContract]
[WebGet]
[AspNetCacheProfile("WroxCache")]
String GetProductName();
```

相应地，您应在应用程序的web.config文件中设置缓存配置文件，如下所示：

```
<caching>
    <outputCacheSettings>
        <outputCacheProfiles>
            <add name="WroxCache" duration="60" varyByParam="format"/>
        </outputCacheProfiles>
    </outputCacheSettings>
</caching>
```

此功能可显著减少标准Web Get请求对Web服务器的负载。在与HTTP POST提交过程一起使用时，无法缓存请求。类似于ASP.NET的输出缓存配置，您使用varyByParams选项来配置将导致创建不同缓存键的特定参数。

## 路由服务

路由是WCF 4.0中的一项功能，用于确定消息应如何转发，以及当客户端请求到达时如何处理。筛选器确定路由服务如何将来自客户端的请求重定向到特定的WCF服务。这些筛选器使用路由表与相应的WCF服务终结点进行映射。以下是可用的筛选器类型：

- Action
- Address
- AddressPrefix

