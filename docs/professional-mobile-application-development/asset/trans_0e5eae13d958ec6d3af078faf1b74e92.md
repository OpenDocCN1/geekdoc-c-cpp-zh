

需要将 /var/OData/services/DerbyNames/service.config.xml 中 Service 元素的内容作为子元素复制到 /var/www/OData/services/service.config.xml 的 services 元素中。

复制到该位置后，需要做一些小更改：

- 1. 将 Service 节点更改为小写。
- 2. 将路径节点中的反斜杠 (\\) 替换为正斜杠 (/)，以便路径在 Linux 上有效。
- 3. 将路径节点中的 Services 更改为小写。

进行这些更改后，文件应如下所示：

```
<?xml version="1.0"?>
<configuration>
<services>
<service Name="DerbyNames.svc">
<path>services/DerbyNames/DerbyNamesDataService.php</path>
<classname>DerbyNamesDataService</classname>
<baseURL>/DerbyNames.svc</baseURL>
</service>
</services>
</configuration>
```

使用 Web 浏览器导航到 http://localhost/DerbyNames.svc/DerbyNames。Firefox 将显示 XML 文档，如图 3-32 所示。

![](img/a2ee65fa12dec630c30eee1873b57f84_109_0.png)

图 3-32：Firefox 显示的服务 XML 文档

如果浏览器显示如下错误：

```
Warning: Cannot modify header information - headers already sent by
(output started at /var/www/OData/services/DerbyNames/DerbyNamesQueryProvider.php:390 in /var/www/OData/Dispatcher.php on line 205
```

通过删除第 326 行来编辑文件 /var/www/OData/services/DerbyNames/DerbyNamesQueryProvider.php。在我拥有的版本中，有一个错误会在文件末尾（?> 之后）插入一个空行。

保存文件，然后重新加载 http://localhost/DerbyNames.svc/DerbyNames。图 3-32 所示的 XML 文档应会显示。

一切正常后，就可以利用 OData 功能了！首先，使用 JSON 而不是 XML 来减少 OData 服务调用返回的数据大小。要将格式更改为 JSON，请使用以下 URL：

```
http://localhost/DerbyNames.svc/DerbyNames?$format=json
```

这次浏览器显示原始 JSON，如图 3-33 所示。

![](img/a2ee65fa12dec630c30eee1873b57f84_110_0.png)

图 3-33：服务的 JSON 输出

OData 的另一个功能是它可以通过 HTTP 查询数据。要查询 Lansing Derby Vixens 联盟中的所有球员，请在 Firefox Web 浏览器中输入以下 URL：

```
http://localhost/DerbyNames.svc/DerbyNames?$filter=Leagues eq 'Lansing Derby Vixens'&$format=json
```

Firefox 显示数据库中 Lansing Derby Vixens 联盟的仅有两名球员，如图 3-34 所示。

![](img/a2ee65fa12dec630c30eee1873b57f84_111_0.png)

图 3-34：筛选后的 JSON 数据

OData 使开发人员能够通过 Web 服务快速公开读取、写入、更新和删除操作。本章简要介绍了 OData 的查询功能。要获得 OData 提供的相同功能，查询功能需要花费数小时的开发时间。这些查询功能使服务具有灵活性，从而加快开发速度，因为服务不需要不断修改以满足新要求。要了解本章未展示的 OData 规范和功能的更多信息，请访问 http://odata.org。

本节介绍了如何创建示例数据库、为 OData 配置 Apache、安装 OData 库以及配置 OData 库。OData 是需要提供创建、读取、更新和删除 (CRUD) 操作的 Web 服务的不错选择，因为它以很小的努力提供了如此多的功能和灵活性。

## 调试 Web 服务

尽管出于良好的初衷，但并非所有开发人员都完美无缺，您创建的 Web 服务在首次尝试测试时也不会完全正常工作。本节讨论如何找出出了什么问题的方法。

### 工具

要了解 Web 服务无法正常工作的原因可能很困难，因为运行的大部分代码是标准软件，而不是您或您的团队编写的代码。提供 Web 服务的大部分代码由正在使用的库、代码运行的平台、正在运行的 Web 服务器代码和操作系统代码组成。

### Fiddler

调试 Web 服务时，查看原始请求和响应的功能非常重要。Fiddler 是一款免费的 Windows 工具，正好可以做到这一点。有关安装说明和下载，请访问 http://www.fiddler2.com。

Fiddler 显示其运行所在 Windows 系统的原始 HTTP 流量。这意味着，如果运行 Fiddler 的系统是发出请求的系统，该工具将显示原始 HTTP 服务请求和 HTTP 响应。不幸的是，在开发移动应用程序时，Fiddler 无法显示 HTTP 流量，因为流量来自外部设备。Fiddler 还有一个名为 Composer 的功能，允许创建和执行原始 HTTP 请求。Composer 功能可用于测试和调试服务。当调试表现异常的 Web 服务时，我通常从使请求和响应按预期工作开始。我将 Fiddler 请求生成器配置为针对我的 localhost，这也使我能够在代码中设置断点。请求和响应正常工作后，我确保我的代码传递的数据与我在 Fiddler 中生成的数据匹配。

使用 Fiddler 成功调试 Web 服务的两个最重要的功能是筛选器和 Composer。Fiddler 运行时会捕获其运行所在机器上的所有 HTTP 流量。这通常是太多数据，掩盖了重要的 Web 调用。Fiddler 具有筛选器的概念，允许用户隐藏不感兴趣的 HTTP 流量。我通常使用 Hosts 筛选器仅显示来自 localhost 和 http://www.GravityWorksDesign.com 的流量，如图 3-35 所示。

![](img/a2ee65fa12dec630c30eee1873b57f84_113_0.png)

图 3-35：Fiddler 筛选器选项卡

我经常使用的另一个功能是 Composer。Composer 允许组装要执行的精确 HTTP 请求。这对于了解 Web 服务调用为何无法正常工作非常有用，尤其是使用 HTTP Accept 头的请求，因为默认 Web 浏览器无法执行此类请求。

图 3-36 显示了使用 Fiddler 构建 HTTP POST 请求以将球员添加到本章前面创建的 WCF 服务。

![](img/a2ee65fa12dec630c30eee1873b57f84_113_1.png)

图 3-36：Fiddler Composer 选项卡

Fiddler 是 Windows 平台调试的必备工具。

### Wireshark 和 Mac HTTP 客户端

在 Macintosh 平台上开发服务时，我使用 Mac HTTP 客户端来测试 Web 服务请求。不幸的是，它不像 Fiddler 那样捕获流量。当我需要在 Macintosh 或 Linux 平台上捕获流量时，我会使用 Wireshark (http://www.wireshark.org/download.html)，这是一款免费的开源调试工具，比 Fiddler 或 Mac HTTP 客户端先进得多。Wireshark 是一种高级数据包分析工具，用于 HTTP 流量分析以及任何其他网络流量，例如调试 IP 电话。就我仅调试 HTTP Web 调用的简单需求而言，Wireshark 的额外功能和复杂性使其更难使用。对于不在 Windows 平台上开发 Web 服务的人来说，Wireshark 将是一个关键工具。图 3-37 显示了 Wireshark 在 Linux 上的运行情况。

![](img/a2ee65fa12dec630c30eee1873b57f84_114_0.png)

图 3-37：Wireshark 在 Linux 上的运行情况

## 高级 Web 服务技术

本节介绍两种高级 Web 服务技术：Web Sockets 和 Web 服务回调。这些技术对于可使用的 Web 服务不是必需的，但可以帮助服务高效运行。

### Web Sockets

HTTP 协议旨在让服务器响应客户端请求。客户端请求资源，服务器交付该资源。如果服务器想要向客户端交付资源，就会出现问题。例如，像 http://www.google.com/finance?q=p 这样的股票查看网站，如果能在股票数据变化时更新客户端上的数据，将更有价值。当前最受支持的方法是让客户端不断询问服务器“你有新数据吗？”这种方法很浪费，因为答案通常是否定的。该方法称为轮询。使用 Web Sockets，Web 服务器可以向客户端交付新数据，而无需客户端请求新信息。

就本文撰写时而言，Web Sockets 是一项新兴技术，并非所有浏览器都支持。随着支持变得更加主流，电子邮件、天气、交通信息等 Web 应用程序将受益于服务器在有更及时信息时通知客户端的能力。

### Web 服务回调

有时 Web 服务在完成后需要调用另一个服务。例如，如果公开一个传真传送 Web 服务，传真发送需要很长时间。提交传真请求时，调用服务应发出请求然后断开连接，而不是等待结果。但是，调用服务最终需要知道传真的结果。要启用此 Web 服务，使用回调。请考虑以下 POST 请求：

```
POST http://faxservice.com/fax/000123456 HTTP/1.1
Host: faxservice.com
content-type: application/json
Content-Length: 107

{
"faxId": "9839384",
"OnComplete": "http://www.gravityworksdesign.com/faxresultreceiver",
"MessageBody": "sending a fax"
}
```

请求者提交该 HTTP POST 请求以通知传真服务向 000123456 发送传真。传真服务执行该请求并获得结果后，它会调用 http://www.EXAMPLE.com/faxresultreceiver 的 OnComplete 服务，传递结果和 faxID。这使原始请求者能够将该 faxId 和结果与其发起的请求匹配。

## 摘要

本章涵盖了大量内容。最初，本章讨论了 Web 服务的总体概念，然后深入探讨了基于各种技术的示例服务的具体实现。第一个演练在 Linux 平台上创建了一个 OData Web 服务。接下来的一组演练专注于 Windows 平台上的三种 Microsoft 技术：WCF、OData 和 ASP.NET MVC。

