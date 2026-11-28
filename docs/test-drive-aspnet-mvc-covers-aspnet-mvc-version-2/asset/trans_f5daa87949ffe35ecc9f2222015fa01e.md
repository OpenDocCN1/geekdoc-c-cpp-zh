

请求。连接成功后，它将返回一个 System.Net.HttpWebResponse，我们将使用它来提取接收到的数据。

首先，我们将创建一个名为 TodoWebServiceTest 的新测试夹具，用于处理本节的测试。第一个测试将验证身份验证是否正常工作：

```
[TestFixture]
public class TodoWebServiceTest
{
    [Test]
    public void Should_Authenticate_Against_Form()
    {
        HttpWebResponse response =
            WebServiceUtil.AuthenticateWithForms("jonathan", "password",
                "http://localhost:1901/Account/LogOn");

        Assert.AreEqual(1, response.Cookies.Count);
        Assert.AreEqual(".ASPXAUTH", response.Cookies[0].Name);
    }
}
```

在这里，我们创建一个 Web 请求，它将返回一个名为 WebServiceUtil 的新类的 HttpWebResponse。方法 AuthenticateWithForms() 接受用户名、密码以及 AccountController 的操作 LogOn() 的 URL。

如果身份验证成功，响应将恰好包含一个 Cookie。该 Cookie 将具有默认名称 .AUTH，并包含用于未来请求的身份验证令牌。您可以在 Web.config 文件的身份验证部分中更改 ASP.NET 为此 Cookie 赋予的名称，但就我们在此处的目的而言，默认名称即可。

为了使测试通过，我们需要在 Web 项目的新 Common 目录中创建 WebServiceUtil。

```
public class WebServiceUtil
{
    public static HttpWebResponse AuthenticateWithForms(string username,
        string password, string url)
    {
        string parameters = "__userName=" + username +
            "&__password=" + password + "&__rememberMe=true";

        return SendWebRequest(url, parameters,
            "application/x-www-form-urlencoded");
    }
}
```

```
public static HttpWebResponse SendWebRequest(string uri,
string parameters, string contentType, params Cookie[] cookies)
{
    var request = (HttpWebRequest) WebRequest.Create(uri);
    request.CookieContainer = new CookieContainer();
    if (cookies != null)
        cookies.ToList().ForEach(cookie =>
        request.CookieContainer.Add(cookie));

    request.AllowAutoRedirect = false;
    request.Method = "POST";
    request.ContentType = contentType;
    request.ContentLength = parameters.Length;

    using (var requestWriter = new StreamWriter(
        request.GetRequestStream(), System.Text.Encoding.ASCII))
    {
        requestWriter.Write(parameters);
    }

    return (HttpWebResponse) request.GetResponse();
}
```

在第 7 行，我们将传入的参数转换为 Web 服务将接受的查询字符串。然后我们指定请求的内容类型为 application/x-www-form-urlencoded。这会让服务知道这是一个表单请求。

对方法 SendWebRequest(string uri, string parameters, string contentType, params Cookie[] cookies) 的调用将创建 HttpWebRequest。新请求是通过 WebRequest 的静态方法 Create(string uri) 创建的。我们还在第 21 行构建了该方法以接受 Cookie。这样我们就可以重用此方法来进行身份验证请求。此外，它可用于 GET 和 POST 请求。我们在第 24 行将其硬编码为 POST，因为我们发送的所有请求都将接受此方法。

为了将参数写入请求流，我们在第 31 行使用 HttpWebRequest 的 GetRequestStream() 上的 StreamWriter。此示例将参数编码为 ASCII 格式。然后我们的方法通过调用 GetResponse() 方法返回一个 HttpWebResponse。

您需要启动 Web 浏览器，然后运行测试，测试现在将通过。或者，如果重新启动网站变得令人烦恼，您可以将网站本地部署到 Internet Information Services (IIS)。这在第 12.2 节“将网站本地部署到 IIS”中介绍，在第 256 页。

既然身份验证已正常工作，我们可以着手以 XML 形式获取 Todo 列表了。

## 将模型列为 XML

在下一个测试中，我们需要创建两个请求：一个用于身份验证，另一个用于通过 Index() 操作调用 Todo 列表。目标是返回一个 XML 文档，而不是 Todo 的 HTML 表示。虽然这是作为测试编写的，但这段代码将与其他开发者（如果使用 .NET）访问此服务时使用的代码类似。

```
[Test]
public void Should_Get_List_Of_Todos_As_XML()
{
    var authenticateResponse =
        WebServiceUtil.AuthenticateWithForms("jonathan", "password",
            "http://localhost:1901/Account/LogOn");

    var responseWithXML =
        WebServiceUtil.SendWebRequest("http://localhost:1901/Todo/",
            string.Empty, "text/xml", authenticateResponse.Cookies[0]);

    var xmlReader = XmlReader.Create(
        responseWithXML.GetResponseStream());

    XDocument todoDoc = XDocument.Load(xmlReader);

    Assert.AreEqual("ArrayOfTodo", todoDoc.Root.Name.ToString());
    Assert.AreEqual("Todo",
        todoDoc.Root.Elements("Todo").First().Name.ToString());
    Assert.AreEqual("Title", todoDoc.Root.Elements("Todo").
        Elements("Title").First().Name.ToString());
    Assert.AreEqual("Id", todoDoc.Root.Elements("Todo").
        Elements("Id").First().Name.ToString());
}
```

首先，我们在第 6 行通过身份验证获取一个 Cookie。然后，一旦获得令牌，我们就可以将其传递给第 10 行的第二个请求。然后，我们必须将请求标头设置为 text/xml，以便我们的控制器操作意识到这是一个 Web 服务请求。

从这个请求中，我们期望一个 XML 文档，其根节点为 list-todo，并包含两个 todo 元素。每个元素都将有一个 title 和 id。

要从响应中获取此 XML，我们使用 XmlReader，它提供了一种简单的方法来解析我们要断言的元素。现在我们将使此测试通过：

```
Download webServices/todoController.cs

public ActionResult Index()
{
    ViewData["UserName"] = User.Identity.Name;

    ViewData.Model = repository.GetAll();

    if (Request.Headers["Content-Type"] == "text/xml")
        return new XmlResult(ViewData.Model);
    else
        return View();
}
```

我们在此操作中只做了很少的修改。我们只是添加一个检查，以查看 Request.Header["Content-Type"] 是否为 text/xml 类型。如果是，我们返回一个 XmlResult。这个类来自 MVC Contrib，并将自动将您的模型序列化为 XML。

您可以使用类似的模式将结果作为 JSON 返回。只需将 HTTP 的 accept 标头设置为 text/json，并在控制器操作中检查该标头即可。

因此，我们现在知道如何从 Web 服务返回 XML，但我们还需要向服务发送 XML。接下来，我们将把 XML 作为请求的一部分来创建一个 Todo。

## 使用模型绑定在请求中发送 XML

一些开发者可能不习惯向您的 Web 服务发送参数查询字符串。这是因为如果您更改模型中任何成员的名称，就会破坏他们的代码。例如，如果我们将 todo 的 Title 属性更改为 Name，将迫使其他开发者修改他们的代码。破坏您自己的单元测试是可以接受的；通过更改接口来破坏他人的代码就是自找麻烦。

幸运的是，MVC 还有一个名为模型绑定的扩展点，它让我们能够创建程序员可以依赖的、不易变动的接口。

我们将为我们的 Todo 类创建一个自定义模型绑定器。我们将称其为 TopicXmlBinder。MVC 允许我们使用 ModelBinderAttribute 将模型绑定器应用于操作参数旁边。这将重写 DefaultModelBinder，后者将表单请求转换为模型。

这意味着我们可以安全地更改 Todo 模型，并使用此自定义绑定器类将其映射回 XML。让我们编写测试来驱动绑定器的代码：

下载 webservices/WebServiceTests.cs

```csharp
[Test]
public void Should_Send_Xml_To_Create_Todo()
{
    var xdoc = new XDocument(
        new XDeclaration("1.0", "utf-8", "yes"),
        new XElement("todo", new XElement("title", "foo")));

    string xml = xdoc.Declaration + xdoc.ToString(SaveOptions.None);

    var authRequest =
        WebServiceUtil.AuthenticateWithForms("jonathan", "password",
            "http://localhost:1901/Account/LogOn");

    var xmlRequest =
        WebServiceUtil.SendWebRequest(
            "http://localhost:1901/Todo/CreateWithXml",
            xml, "text/xml", authRequest.Cookies[0]);

    var xmlReader =
        XmlReader.Create(xmlRequest.GetResponseStream());
    XDocument todoDoc = XDocument.Load(xmlReader);

    Assert.AreEqual("Todo", todoDoc.Root.Name.ToString());
    Assert.AreEqual("foo",
        todoDoc.Root.Element(XName.Get("Title")).Value);
}
```

我们使用一个名为 XDocument 的新 LINQ 类，它比使用较旧的 Microsoft System.Xml 命名空间更容易构建 XML 文档。使用 XDocument，我们将构建一个格式正确的 Todo XML。为了同时发送 XML 声明和文档内容，我们在第 8 行将它们连接在一起。

与之前的测试类似，我们发出一个身份验证请求以获取 Cookie。

我们使用 RESTful 名称来表示我们正在使用 XML 进行创建，因此该操作称为 CreateWithXml()。但是，如果您发布的接口可能有多个版本，最好在 URL 中体现这一点。做到这一点的最简单方法是部署一个

