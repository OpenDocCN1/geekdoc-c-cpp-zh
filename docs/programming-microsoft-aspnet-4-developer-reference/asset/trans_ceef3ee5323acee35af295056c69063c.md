

可以通过调用相应 Configuration 类上的 Save 方法来持久化更改。

以下代码片段演示了如何以编程方式向当前应用程序添加新的 HTTP 处理程序：

```
var name = @"system.web/httpHandlers";
var path = "/myapp";
var config = WebConfigurationManager.OpenWebConfiguration(path);
var section = (HttpHandlersSection) config.GetSection(name);
var newHandler = new HttpHandlerAction("*.xyz", "System.Web.HttpForbiddenHandler", "*");
section.Handlers.Add(newHandler);
config.Save();
```

新添加的处理程序配置系统，以便阻止对 .xyz 文件的请求。

应用程序的 web.config 文件将按如下方式修改：

```
<httpHandlers>
  ...
  <add path="*.xyz"
       verb="*"
       type="System.Web.HttpForbiddenHandler" />
</httpHandlers>
```

要重新启用 .xyz 资源，需要移除刚刚添加的处理程序。以下代码演示了如何以编程方式执行此操作：

```
var name = @"system.web/httpHandlers";
var path = "/myapp";
var config = WebConfigurationManager.OpenWebConfiguration(path);
var section = (HttpHandlersSection) config.GetSection(name);
section.Handlers.Remove("*", ".xyz");
config.Save();
```

此后，对 .xyz 资源的任何请求都可能会产生或许更为熟悉的“资源未找到”消息。

## 加密节

在讨论 <protectedData> 节时列出的例外情况除外，配置文件中的所有节都可以使用配置 API 以编程方式加密，也可以使用命令行工具在脱机模式下加密。让我们先探讨后一种选项。

## 使用命令行工具

您使用流行系统工具的最新版本：aspnet_regiis.exe。以下是使用该实用工具为 /MyApp 应用程序加密连接字符串的示例。请注意，节名称区分大小写。

```
aspnet_regiis.exe -pe connectionStrings -app /MyApp
```

运行此命令后，web.config 的外观会有所不同。<connectionStrings> 节现在包含一个子节 <EncryptedData>，加密内容存储于此。加密后打开 web.config 文件，您会看到类似以下内容：

```
<configuration>
<connectionStrings
configProtectionProvider="RsaProtectedConfigurationProvider">
<EncryptedData>
...
<CipherData>
<CipherValue>Gy0vFQ ... </CipherValue>
</CipherData>
</EncryptedData>
</connectionStrings>
</configuration>
```

要将 web.config 文件恢复到原始的明文状态，请在上述命令行中使用 -pd 开关代替 -pe。幸运的是，这种加密形式对应用程序完全透明，应用程序将像以前一样继续工作。

## 使用编程方法

要以编程方式加密和解密节，请使用定义在 SectionInformation 对象上的 ProtectSection 和 UnprotectSection 方法。具体操作如下：

```
var name = "connectionStrings";
var path = "/myApp";
var provider = "RsaProtectedConfigurationProvider";
var config = WebConfigurationManager.OpenWebConfiguration(path);
var section = (ConnectionStringsSection) config.GetSection(name);
section.SectionInformation.ProtectSection(provider);
config.Save();
```

要取消保护，请将 ProtectSection 的调用更改为以下内容：

```
section.SectionInformation.UnprotectSection();
config.Save();
```

请注意，持久化更改仍然需要在 Configuration 对象上调用 Save 方法。

## 选择加密提供程序

只要在 Visual Studio 内嵌的本地 Web 服务器中运行，任何使用受保护节的页面都能完美运行。如果您从规范（且更加现实）的 IIS 虚拟文件夹中访问同一页面，可能会遇到 RSA 提供程序配置错误。这是怎么回事？

基于 RSA 的提供程序（如果您使用命令行工具，则为默认保护提供程序）需要一个密钥容器才能工作。安装时会创建一个名为 NetFrameworkConfigurationKey 的默认密钥容器。aspnet_regiis.exe 实用工具提供了许多命令行开关，供您添加、删除和编辑密钥容器。关键点是，在使用 RSA 保护的配置提供程序之前，您需要有一个已创建的密钥容器。容器不仅必须存在，还需要与尝试调用它的用户帐户关联。系统帐户（运行本地 Web 服务器）已列在容器中；您的 Web 服务器上的 ASP.NET 帐户可能未列入。请注意，只有在使用 RSA 提供程序时，才需要授予密钥容器的访问权限。

假设您在 NETWORK SERVICE 帐户（Windows Server 2003 计算机上的默认帐户）下运行 ASP.NET，则需要以下代码为用户添加对容器的访问权限：

```
aspnet_regiis.exe -pa "NetFrameworkConfigurationKey"
"NT AUTHORITY\NETWORK SERVICE"
```

重要的是，您需要指定完整的帐户名，如上述代码所示。在默认使用 ApplicationPoolIdentity 而非 NETWORK SERVICE 的 IIS 7.5 中，您应如何准确标识该帐户？操作方法如下：

```
aspnet_regiis.exe -pa "NetFrameworkConfigurationKey"
"IIS APPPOOL\YourAppPool"
```

使用 IIS APPPOOL，后跟您要检索其标识的 IIS 应用程序池的名称。

RSA 和 DPAPI 提供程序都是加密敏感数据的绝佳选择。DPAPI 提供程序极大地简化了密钥管理过程——密钥基于机器凭据生成，可由在机器上运行的所有进程访问。出于同样的原因，DPAPI 提供程序不适合在 Web 场场景中保护节，因为同一加密的 web.config 文件将部署到多个服务器。在这种情况下，您要么在每台机器上手动加密所有 web.config 文件，要么将相同的容器密钥复制到所有服务器。要实现此目的，请为应用程序创建一个密钥容器，将其导出到 XML 文件，并在每个需要解密加密 web.config 文件的服务器上导入它。要创建密钥容器，请按以下步骤操作。在此处必须使用命令行实用工具。

```
aspnet_regiis.exe -pc YourContainerName -exp
```

接下来，将密钥容器导出到 XML 文件：

```
aspnet_regiis.exe -px YourContainerName YourXmlFile.xml
```

接下来，将 XML 文件移动到每台服务器，并按如下方式导入：

```
aspnet_regiis.exe -pi YourContainerName YourXmlFile.xml
```

最后一步，授予 ASP.NET 帐户访问容器的权限。

> 注意 有关 aspnet_regiis 工具及其命令行的更多信息，请参阅以下 URL：http://msdn.microsoft.com/en-us/library/k6h9c8zh(VS.80).aspx.

## 创建自定义配置节

配置文件的预定义 XML 架构在大多数情况下都能满足需求，但当您需要持久化复杂且结构化的信息时，现有架构似乎都不够强大。此时，您有两种可能的解决方法。您可以干脆不使用标准配置文件，而是使用根据您认为适合数据的架构编写的普通 XML 文件。或者，您可以将 XML 配置数据嵌入标准应用程序配置文件中，但提供一个量身定制的配置节处理程序来读取它。

创建新节（加上可选的新节组）需要编辑 web.config 文件以注册该节（或节组）。在注册新节时，您需要指定节处理程序组件——即负责将节内容解析为可处理数据的软件片段。取决于您打算在节中存储什么类型的数据，您可以使用现有处理程序之一，或者更有可能的是，创建自己的节处理程序。

在 ASP.NET 中，配置节处理程序是最终继承自 ConfigurationSection 类的类。节处理程序类定义公共属性，并将它们映射到 XML 元素中的属性。此外，这些类属性使用名为 ConfigurationProperty 的特殊特性进行装饰。以下示例演示了如何为只有一个属性（pageBackColor）的新 <MyPages> 节创建处理程序：

```
public class MyPagesSection : ConfigurationSection
{
    private static readonly ConfigurationProperty propBackColor = null;

    static MyPagesSection()
    {
        MyPagesSection.propBackColor = new ConfigurationProperty(
            "PageBackColor", typeof(string), "yellow",
            ConfigurationPropertyOptions.IsRequired);
    }
}
```
