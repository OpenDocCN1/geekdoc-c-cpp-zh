
为任何受支持版本的 Web 服务创建单独的网站。你将在第 12 章“构建与部署”（第 247 页）中了解更多关于创建自动化部署的内容。否则，当你对服务进行更改时，可能会破坏其他开发人员的代码。

最后，我们收到响应并使用 XmlReader 解析 XML。然后我们可以针对不同的元素进行断言，并验证信息是否正确。现在让我们让测试通过。

在 Models/Binders 目录中创建一个新的绑定器：

下载 webServices/todoXmlBinders

```
public class TodoXmlBinder : IModelBinder
{
    public object BindModel(ControllerContext controllerContext,
        ModelBindingContext bindingContext)
    {
        using (var reader = new StreamReader(
            controllerContext.RequestContext.
            HttpContext.Request.InputStream)
        {
            var rawXml = XmlReader.Create(reader);
            XDocument doc = XDocument.Load(rawXml);
            var todoTitle = doc.Root.Element(XName.Get("title")).Value;

            var todo = new Todo();
            todo.Title = todoTitle;

            return todo;
        }
    }
}
```

模型绑定器都实现 IModelBinder 接口。该接口公开了 BindModel() 方法，该方法同时包含 ControllerContext 和 ModelBindingContext。ControllerContext 让我们可以访问 HttpContext。我们使用它在第 8 行获取原始 InputStream。

从流中我们创建一个 XmlReader，它允许我们解析 XML 文档。在第 14 行，我们创建新的 Todo 并从请求中为其赋值。为了完成绑定，我们将 bindingContext.Model 设置为新的 Todo，并在第 16 行返回模型。

测试尚未通过，因为我们需要在控制器上创建新的操作：

下载 webServices/todoControllers

```
[Authorize]
[AcceptVerbs(HttpVerbs.Post)]
public ActionResult CreateWithXml(
[ModelBinder(typeof(TodoXmlBinder))] Todo todo)
{
    Create(todo);
    return new XmlResult(todo);
}
```

该操作委托给现有的 Create() 来完成工作。由于模型绑定器已将 XML 映射到模型，这里没什么可做的。我们只需调用 XmlResult，以便将新创建的 Todo 的 XML 版本返回给提交请求的应用程序。测试现在已通过，我们可以休息一下。

现在我们有一个完全发布的 RESTful Web 服务了！以这种方式公开服务，不仅使我们能够与其他应用程序进行简单集成，还通过重用 Create() 操作应用了 DRY 原则。

既然我们已经学习了如何发布自己的 Web 服务，现在可以着手使用其他人的服务了。

## 10.3 发布到 Blogger

假设你要通过在 http://www.blogger.com/ 上创建帐户来开始写博客。Blogger 是一个免费网站，允许你将想法和观点发布给任何想要阅读的人。

写一篇像样的博客文章需要时间和精力。为 GetOrganized 添加一个将 Todo 转换为草稿博客文章的功能，可以在发布过程中节省宝贵的时间。

我们将演示如何使用 Blogger 完成此操作；然后你可以使用相同的知识与其他服务集成。对于 Blogger，这是一个两步过程，如下一页的图 10.3 所示。

Google 一直致力于让开发人员能够访问其服务。其 GData 接口允许对大多数服务（包括 Blogger）进行授权和发布。要访问其服务，我们首先需要使用 AuthSub 接口进行身份验证。3

![](img/320cd084e0bdaf97366e27906718bb67_208_0.png)

```
[TestFixture]
public class BloggerGatewayTest
{
```

3. http://code.google.com/apis/accounts/docs/AuthSub.html#AuthSubRequest

![](img/320cd084e0bdaf97366e27906718bb67_209_0.png)

图 10.3：首先进行身份验证，然后发布你的博客文章。

```
[Test]
public void Should_Authenticate_With_Blogger()
{
    var gateway = new BloggerGateway();
    var googleURL = gateway.AuthenticateURL("foo");

    Assert.AreEqual(
        "https://www.google.com/accounts/AuthSubRequest?" +
        "next=http://10.1.0.12:12901/Todo/BloggerAuthorized" +
        "?title=Foo&scope=" +
        "http://www.blogger.com/feeds/2580952471083668495/" +
        "posts/default", googleURL);
}
```

我们创建 BloggerGateway 的实例来封装与 Blogger 通信所需的逻辑。Google 的 Web 服务需要人工交互才能允许我们的网站访问其 Google 帐户（请参阅下一页的侧边栏）。因此，我们需要发送其他信息，例如 Todo 的文件，因为 Google 会将我们重定向到我们提供的 URL。

## 桩 + Web 服务 = 更少的头疼

模拟框架的另一种有效用途是为你交互的 Web 服务创建桩。这样在本地开发时就不需要这些服务可用了。为此，只需在 Castle Windsor 中注册一个桩，而不是调用真实 Web 服务的类。

要验证所有这些都已发生，我们只需检查响应 URL 中是否存在 google，并检查我们的参数是否存在。让我们让这个测试通过：

下载 WebServices/BloggerGateway.cs

```
public class BloggerGateway
{
    const string ipAddressOfSite = "10.1.10.12";
    const long blogId = 2580952471083668495;

    public string AuthenticateURL(string todoTitle)
    {
        return string.Format(
            "https://www.google.com/accounts/AuthSubRequest" +
            "?next=http://[0]/Todo/BloggerAuthorized?title=[1]" +
            "&scope=http://www.blogger.com/feeds/[2]/posts/default"
            , ipAddressOfSite, todoTitle, blogId);
    }
}
```

我们将使用我的博客作为测试用例。4 让我们对我们网站的 IP 地址以及我们想要修改的博客的唯一标识符进行硬编码。我们还传入 Todo 的标题。Google 要求向其服务传递两个参数以进行授权。第一个是 next，它指示 Google 在授权成功后重定向到我们网站的 URL。在此示例中，我们将其设置为我们计算机的 IP 地址。接下来是 scope 参数，它指定我们正在请求信息的 Google 服务的 URL。在这里，我们想要填入我们想要访问的唯一博客地址。

同样，由于身份验证需要人工交互，如果不向 Google 注册我们的网站，我们就无法在此之后实现自动化。因此，目前我们将切换到手动测试来验证网关的其余部分。在用户输入其 Google 帐户凭据后，他们将被重定向到控制器的操作 `BloggerAuthorized()`。

在处理该控制器操作之前，我们首先需要将 `BloggerGateway` 注入构造函数：

下载 webServices/TodoController.cs

```
private readonly TodoRepository repository;
private readonly BloggerGateway gateway;

public TodoController(TodoRepository repository,
    BloggerGateway gateway)
{
    this.repository = repository;
    this.gateway = gateway;
}
```

这正是我们对 Repository 模式所做的；我们在构建对象时传入 `BloggerGateway`。这允许我们为测试目的模拟网关。构造函数修复后，我们现在可以处理 `BloggerAuthorized()` 操作了：

下载 webServices/TodoController.cs

```
public ActionResult BloggerAuthorized(string title, string token)
{
    var todo = repository.GetAll().Where(x => x.Title == title);
    gateway.PublishAsDraft(todo, token);

    return Redirect("http://jonathanmcracken.blogspot.com");
}
```

这是将由 Google 的 Web 服务调用的操作。它将包含由 Google 生成的唯一安全令牌，并且还包含我们的 Todo 标题。此时，我们被授权向 Google API 发出单个请求。

接下来，我们将使用存储库查找适当的模型，然后调用 `BloggerGateway` 的 `PublishAsDraft()` 方法。在成功发布后，我们还将把用户重定向到博客本身以开始撰写。在实际应用程序中，博客地址不会被硬编码。

控制器准备就绪后，我们需要完成网关代码：
