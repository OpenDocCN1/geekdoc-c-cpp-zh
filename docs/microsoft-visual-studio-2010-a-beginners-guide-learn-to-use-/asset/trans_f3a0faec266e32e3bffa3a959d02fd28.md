

![](img/57f8685d8b653269d84a489497e4dd61_341_0.png)

图 11-5 管理工具窗口

- 3. 右键单击“Sites”并选择“Add Web Site”，或单击“Actions”面板上的“Add Web Site”链接以显示“Add Web Site”窗口，如图 11-7 所示。

- 4. 为网站指定名称并指定物理位置。如图 11-7 所示，站点名称为 WcfDemo，站点将物理位于 c:\WebSites\WcfDemo。请注意，“Binding”部分中的“Port”设置为 8080。网站端口的默认值为 80，但只能有一个站点使用该端口。或者，您可以更改主机名并保留端口 80。在此示例中，我们决定将端口设置为 8080，以便网站地址不重叠。如果系统中已使用 8080，请使用不同的端口号。单击“OK”将创建网站。

![](img/57f8685d8b653269d84a489497e4dd61_342_0.png)

图 11-6 IIS 管理器窗口

- 5. 确保在 IIS 管理器中选中了 WcfDemo 网站，并单击 IIS 管理器右侧“Actions”窗格上的“Add FTP Publishing”链接。您将看到“Binding And SSL Settings”窗口，如图 11-8 所示。

- 6. 在“Binding And SSL Settings”窗口上接受默认设置，并单击“Next”以显示“Authentication And Authorization”窗口，如图 11-9 所示。

- 7. 根据您希望谁能访问此网站，在“Authentication And Authorization”窗口上设置选项。“Anonymous”允许任何人访问站点，安全性较低。更安全的选项是限制对您信任的指定用户或组的访问。当有人连接到 FTP 站点时，“Basic authorization”会显示登录屏幕。单击“Finish”将启用此站点的 FTP 访问。

![](img/57f8685d8b653269d84a489497e4dd61_343_0.png)

图 11-7 添加网站窗口

- 8. 在 IIS 管理器中，选择“Application Pools”。应用程序池是一个进程，您可以将网站分配给它。这样可以使网站相互受到保护，因为如果一个进程崩溃，它不会使其他进程中的网站停止工作。IIS 在之前创建网站时，已为您的网站创建了同名的应用程序池。双击以您的网站命名的应用程序池，并将其 .NET Framework 版本设置为 v4。确切的版本号将来可能会有所不同，因此您需要确保它与您在 VS 中构建应用程序所使用的 .NET Framework 版本号相同。

设置好网站后，您可以进行部署，这将在下一部分讨论。

![](img/57f8685d8b653269d84a489497e4dd61_344_0.png)

## 将 WCF 服务部署到 IIS

如果您想在 VS 中运行 WCF 服务，则无需执行任何操作，因为 VS 已将项目设置为使用内置服务器运行。本节的讨论旨在帮助您将服务部署到 Windows 2008 服务器上的 IIS。如果您只想在 VS 中运行 Web 服务，可以暂时跳过本节，转到下一节，了解如何构建与 Web 服务通信的客户端。然后，在您实际准备好部署到 IIS 时，再返回本节。

要部署 Web 服务项目，您需要获取网站地址、修改项目配置文件，并使用 VS 发布工具。

![](img/57f8685d8b653269d84a489497e4dd61_345_0.png)

图 11-9 身份验证和授权窗口

**提示**
发布时，您必须以管理员身份运行 VS。具体操作如下：关闭 VS（如果正在运行），找到 VS 开始菜单项（暂不要单击），右键单击，然后选择“以管理员身份运行”。

前一节中用于创建网站的技术是通过让网站在端口 8080 上运行来区分网站。尽管该网站名为 WcfDemo，但它位于本地计算机上，其域名为 localhost。如果您将 Web 服务部署到已有域的站点，则会使用该域名。例如，C# Station 社区站点的域名为 csharp-station.com，其地址为 http://www.csharp-station.com。某个位置上的每个 Web 服务均由一个 *.svc 文件名来寻址，VS 创建的名称为 WcfDemoCS.CustomerService.svc。将 WcfDemo 站点的各部分组合在一起，得到的地址为 http://localhost:8080/WcfDemoCS.CustomerService.svc。

创建新的 WCF 服务项目时，VS 会向项目添加一个名为 app.config 的文件，该文件仅属于 VS。app.config 文件永远不会随 Web 服务一起部署，但它会生成一个名为 web.config 的文件，该文件会随项目一起部署。在 WPF 项目中，VS 使用 app.config 文件生成一个名为 projectname.exe.config 的文件，该文件位于与 projectname.exe 文件相同的文件夹中。WCF 服务项目不会在输出文件夹中生成配置文件，但在部署时会生成 web.config 文件。部署后，您将很快看到 web.config 文件。

开发期间，您使用 app.config 文件，该文件在项目中易于查找和打开。app.config 文件包含大量信息，因此清单 11-6 是一小段摘录，向您展示了 WCF 配置的主要元素。

### 清单 11-6 app.config 中的 WCF 服务地址

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
...
<system.serviceModel>
<bindings>
...
</bindings>
<client>
<services>
<service name="WcfDemoCS.CustomerService">
...
<endpoint address="mex" binding="mexHttpBinding"
contract="IMetadataExchange" />
<host>
<baseAddresses>
<add baseAddress=
"http://localhost:8732/Design_Time_Addresses
/WcfDemoCS/CustomerService/" />
</baseAddresses>
</host>
</service>
</services>
...
</system.serviceModel>
...
</configuration>
```

按照清单 11-6 中的路径——configuration、system.serviceModel、services、service、host 和 baseAddresses——您将找到一个加粗的 baseAddress 元素。清单 11-6 中的 baseAddress 被分成两行以适应图书排版，但请记住将其合并为一行。baseAddress 声明应用程序可以通过此地址与此服务通信。这是为此 WCF 服务生成的 VS 开发 Web 服务器地址。此前，您已了解如何确定此应用程序的部署地址应该是什么。因此，在部署时，请注释掉开发地址，并将其替换为部署地址，如下所示：

```xml
<baseAddresses>
<!-- add baseAddress=
"http://localhost:8732/Design_Time_Addresses/WcfDemoCS/Service1/" /> -->
<add baseAddress="http://localhost:8080/WcfDemoCS.CustomerService.svc" />
</baseAddresses>
```

<!-- 和 --> 是注释分隔符，它们之间的任何内容都不会被解释为配置的一部分。请注意，部署地址（未注释）被用作基地址。部署后，您可以注释掉部署地址并取消注释开发地址，以便继续使用 VS Web 服务器处理 WCF 服务。

除了 baseAddress 之外，您还需要确保数据库连接已针对部署环境进行更新。在开发环境中，默认 DB 连接字符串默认使用 Integrated Security = true 作为登录凭据，这使用当前登录用户的身份。在部署环境中，结果是应用程序将以分配给网站的应用程序池的身份运行。问题在于，应用程序池无法访问您的数据库。最佳方法是为您的应用程序创建一个专用用户，授予该用户对数据库的访问权限，然后将连接字符串设置为使用该用户的凭据。

在 Windows 操作系统中创建一个用于 SQL Server 的用户，然后授予该用户对数据库的访问权限。如果您使用的是 SQL Server Express 版本，下载免费的 SQL Server Express Management Studio 可能会有所帮助。由于有许多变量可能影响安全设置，请参阅 SQL Server 文档以获取更多指导。本章使用 SQL 身份验证，因此请为 MyShop 数据库创建 Windows 用户或 SQL 用户。

