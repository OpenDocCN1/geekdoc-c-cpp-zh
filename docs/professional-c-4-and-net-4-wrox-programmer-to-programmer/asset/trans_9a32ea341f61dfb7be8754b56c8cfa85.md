

## 使用 ASP.NET 的 Web 服务

### 本章内容

- SOAP 和 WSDL 的语法
- Web 服务如何使用 SOAP 和 WSDL
- 公开和使用 Web 服务
- Web 服务的用途
- 使用 SOAP 标头交换数据

Web 服务是一种通过 HTTP 执行远程方法调用的方式，可以使用简单对象访问协议（SOAP）。在过去，这个问题充满了困难，任何有 DCOM（分布式 COM）经验的人都知道。使用旧技术，在远程服务器上实例化对象、调用方法并获取结果远非简单，而必要的配置更是棘手。

SOAP 极大地简化了事情。这项技术是一种基于 XML 的标准，详细说明了如何以可重复的方式通过 HTTP 进行方法调用。远程 SOAP 服务器能够理解这些调用并为你完成所有艰苦工作，例如实例化所需对象、进行调用，并向客户端返回 SOAP 格式的响应。

.NET Framework 使你能够非常轻松地做到这一点。与 ASP.NET 一样，你可以在服务器上使用完整的 C# 和 .NET 技术，但（也许更重要的是）可以从任何具有对服务器 HTTP 访问权限的平台实现 Web 服务的简单使用。换句话说，可以设想 Linux 代码例如可以使用 ASP.NET Web 服务，甚至是联网冰箱。引用一个现实世界的例子，过去我曾将 ASP.NET Web 服务与 Macromedia Flash 结合使用，大获成功，创建了数据驱动的 Flash 内容。

此外，Web 服务可以使用 Web 服务描述语言（WSDL）进行完全描述，从而允许在运行时动态发现 Web 服务。WSDL 使用带有 XML 架构的 XML 提供所有方法（以及调用它们所需的类型）的描述。Web 服务可用的类型多种多样，从简单的原始类型到完整的 DataSet 对象不等；这使得可以将完整的内存数据库封送到客户端。这可以显著减轻数据库服务器的负载。

> 请注意，本章讨论的是 ASP.NET Web 服务，而不是 WCF Web 服务，WCF Web 服务是 .NET 中较新添加的内容。ASP.NET Web 服务更易于使用，并且对于大多数情况来说绰绰有余，而 Windows Communication Foundation (WCF) Web 服务涵盖了 ASP.NET Web 服务的所有功能并增加了额外功能。有关 WCF 的更多信息，请参见第 43 章。

## SOAP

如前所述，与 Web 服务交换数据的一种方式是 SOAP。这项技术在最初发布时引起了广泛关注，尤其是当微软决定将其用于 .NET Framework 时。仔细想一想，弄清楚 SOAP 究竟如何工作有点像弄清楚 HTTP 如何工作一样——有趣，但并非必不可少。大多数时候，你不必担心与 Web 服务进行交换的格式；它们会自动发生，你会得到想要的结果，每个人都很高兴。

出于这个原因，本节不会深入探讨太多细节，但你会看到一些简单的 SOAP 请求和响应，以便你了解底层发生了什么。

假设你想调用 Web 服务中具有以下签名的方法：

```
int DoSomething(string stringParam, int intParam)
```

此操作所需的 SOAP 标头和正文显示在以下代码中，顶部是 Web 服务的地址（稍后详细介绍）：

```
POST /SomeLocation/myWebService.asmx HTTP/1.1
Host: hostname
Content-Type: text/xml; charset=utf-8
Content-Length: length
SOAPAction: "http://tempuri.org/DoSomething"
<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:xsd="http://www.w3.org/2001/XMLSchema"
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
<soap:Body>
<DoSomething xmlns="http://tempuri.org/">
<stringParam>string</stringParam>
<intParam>int</intParam>
</DoSomething>
</soap:Body>
</soap:Envelope>
```

此处的 length 参数指定内容的总字节大小，并根据发送在 string 和 int 参数中的值而变化。Host 也会根据 Web 服务的位置而变化。

此处引用的 soap 命名空间定义了用于构建消息的各种元素。当通过 HTTP 发送此内容时，实际发送的数据略有不同（但相关）。例如，你可以使用简单的 GET 方法调用前面的方法：

```
GET /SomeLocation/myWebService.asmx/DoSomething?stringParam=aString
HTTP/1.1
Host: hostname
```

此方法的 SOAP 响应如下：

```
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length
<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:xsd="http://www.w3.org/2001/XMLSchema"
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
<soap:Body>
<DoSomethingResponse xmlns="http://tempuri.org/">
<DoSomethingResult><int>content</int></DoSomethingResult>
</DoSomethingResponse>
</soap:Body>
</soap:Envelope>
```

此处的 length 根据内容而变化，在此示例中为 int。

通过 HTTP 的实际响应更简单，如本示例所示：

```
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0"?>
<int xmlns="http://tempuri.org/">int</int>
```

这是一种更简单的 XML 格式。

正如本节开头所讨论的，这一切的妙处在于你可以完全忽略它。只有当你想做一些非常奇怪的事情时，确切的语法才变得重要。

## WSDL

WSDL 完全描述了 Web 服务、可用的方法以及调用这些方法的各种方式。确切的过程细节对你帮助不大，但总体了解很有用。

WSDL 是另一种完全符合 XML 规范的语法，它通过可用方法、这些方法使用的类型、通过各种协议（纯 SOAP、HTTP GET 等）发送到和从方法发送的请求和响应消息的格式，以及这些规范之间的各种绑定来指定 Web 服务。WSDL 被各种客户端理解——不仅限于 .NET 客户端，还包括 Macromedia Flash 等其他客户端，如本章介绍中所述。

WSDL 文件中最重要的部分可能是类型定义部分。此部分使用 XML 架构来描述可用于数据交换的 XML 元素及其关系的格式。

例如，上一节中用作示例的 Web 服务方法：

```
int DoSomething(string stringParam, int intParam)
```

将为请求声明如下类型：

```
<?xml version="1.0" encoding="utf-8"?>
<definitions xmlns:tns="http://schemas.xmlsoap.org/wsdl/"
xmlns:soap="http://schemas.xmlsoap.org/wsdl/soap/"
xmlns:xsd="http://www.w3.org/2001/XMLSchema"
xmlns:soapenc="http://schemas.xmlsoap.org/soap/encoding/"
xmlns:wsdl="http://schemas.xmlsoap.org/wsdl/"
targetNamespace="http://tempuri.org/">
<s:schema elementFormDefault="qualified"
targetNamespace="http://tempuri.org/">
<s:element name="DoSomething">
<s:complexType>
<s:sequence>
<s:element minOccurs="0" maxOccurs="1" name="stringParam"
type="s:string" />
<s:element minOccurs="1" maxOccurs="1" name="intParam"
type="s:int" />
</s:sequence>
</s:complexType>
</s:element>
<s:element name="DoSomethingResponse">
<s:complexType>
<s:sequence>
<s:element minOccurs="0" maxOccurs="1" name="DoSomethingResult"
type="s:int" />
</s:sequence>
</s:complexType>
</s:element>
</s:schema>
</definitions>
</s:schema>
    <wsi:types>
    <other definitions>...
    </definitions>
```

这些类型是你之前看到的 SOAP 和 HTTP 请求和响应所需的全部内容，并在文件中绑定到这些操作。所有类型都使用标准 XML 架构语法指定，例如：

```
<s:element name="DoSomethingResponse">
    <s:complexType>
        <s:sequence>
            <s:element minOccurs="1" maxOccurs="1" name="DoSomethingResult">
                <s:complexType>
            </s:sequence>
        </s:complexType>
    </s:element>
```

这指定了一个名为 DoSomethingResponse 的元素，它有一个名为 DoSomethingResult 的子元素，其中包含一个整数。此整数必须出现 1 到 1 次，这意味着必须包含它。如果你有权访问 Web 服务的 WSDL，可以使用它。如你很快将看到，这并不难做到。简要了解 SOAP 和 WSDL 之后，是时候继续讨论如何创建和使用 Web 服务了。

## WEB 服务

本章中有关 Web 服务的信息分为两个小节：

- “公开 Web 服务”，涉及编写 Web 服务并将其放置在 Web 服务器上。
- “使用 Web 服务”，涵盖在客户端应用程序中使用 Web 服务。

### 公开 Web 服务

Web 服务通过将代码直接放入 .asmx 文件或从这些文件引用 Web 服务类来公开。与 ASP.NET 页面一样，在 Visual Studio .NET 中创建 Web 服务使用后一种方法，你也将出于演示目的使用此方法。

在 C:\ProCSharp\Chapter55 目录中创建 Web 服务项目（通过“文件”➤“新建”➤“网站...”），并将其命名为 PCSWebService1（参见图 55-1）。创建 Web 服务项目生成的一组文件与创建 Web 应用程序项目类似，并且你拥有相同的项目创建位置选项。事实上，唯一的区别是，而不是名为 Default.aspx 的文件，会创建一个名为 Service.asmx 的文件，其代码隐藏在 app_code/Service.cs 中。

![](img/70ec1e507fa16a933b9a183760a019c9_1773_0.png)

