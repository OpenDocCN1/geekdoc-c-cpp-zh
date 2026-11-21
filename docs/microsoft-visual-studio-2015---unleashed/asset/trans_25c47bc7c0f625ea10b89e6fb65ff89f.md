

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_937_0.png)

## 图 19.3 选择 ASP.NET 5 Web API 模板以创建用于编写 REST 服务的项目。

请注意，在图 19.3 中有多个 ASP.NET 模板。您可以使用所有这些模板创建 Web 服务。有一个 Web API 模板面向使用 ASP.NET 4.6 应用程序堆栈来创建 HTTP 服务。还有一个面向 ASP.NET 5。ASP.NET 5 Web 站点模板包含创建面向新 5.0 应用程序堆栈的 Web API 服务所需的一切。如第 17 章和第 18 章所讨论，此模板还包括网站的基础内容。

图 19.4 显示了使用 ASP.NET 5 Web API 模板创建的新项目的解决方案资源管理器。请注意，项目包含一个 Controllers 文件夹；这是您按照 ASP.NET MVC 模式编写 Web API 方法的位置。该图还显示了相对于服务应用程序的 DNX Core 5.0 框架的引用库。未显示的是 `Startup.cs`；它包含为 MVC 配置的 ASP.NET 请求管道和 HTTP 请求管道。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_938_0.png)

## 图 19.4 使用 ASP.NET 5 Web API 模板构建仅用于 REST 服务的项目。

## 定义模型

第 17 章介绍了 ASP.NET MVC 应用程序。请回顾，在此模式中，有一个表示业务对象及其持久层的 Model。Controller 用于管理来自站点 HTTP 流量的请求和响应。Views 当然允许您向用户呈现用户界面 (UI)。ASP.NET Web API 服务模型利用相同的模式。您为数据定义模型，并为处理服务请求和响应定义控制器。（当然，没有真正的 UI，因此也没有 Views。）

ASP.NET Web API 框架处理将模型对象转换为可嵌入 HTTP 响应消息的序列化数据的样板工作。此序列化通常为 JSON 或 XML，但也可以是其他格式。这样一来，能够发出基本 HTTP GET 或 POST 请求并以 JSON、XML 或相关格式读取响应的客户端即可与您的服务协同工作。事实上，客户端调用可以指示其需要的格式（称为内容协商），作为 HTTP 请求中 Accept 标头的一部分。

例如，让我们来创建一组用于管理客户对象的服务。为入门，我们将创建一个简单的类来表示模型：在此例中，即客户。为此，我们从名为 WebApiService 的 ASP.NET 5 Web API 模板项目开始，并遵循以下基本步骤：

- 1. 在解决方案资源管理器中向项目添加名为 Models 的文件夹。
- 2. 向 `Models` 文件夹添加一个类，并将类命名为 `Customer`。
- 3. 在 `Customer` 顶部为 `System.ComponentModel.DataAnnotations` 编写 `using` 语句。
- 4. 编写简单属性以表示客户。
- 5. 添加数据注释以添加字段级验证。

清单 19.1 显示了此简单 `Customer` 模型类的示例。请注意，这与第 17 章中创建的模型类似。接下来，我们将使用此模型创建 HTTP 服务。

## 清单 19.1 Customer.cs 模型类

单击此处查看代码图像

```
using System;
using System.ComponentModel.DataAnnotations;

namespace WebApiService.Models
{
    public class Customer
    {
        public int Id { get; set; }

        [Required]
        public string Name { get; set; }

        [Required, EmailAddress]
        public string Email { get; set; }

        public bool OptInEmail { get; set; }

        public string Notes { get; set; }
    }
}
```

## 创建服务（控制器）

我们将从从头开始编写服务的示例入手。首先，我们将向一直在使用的项目添加一个控制器类。以下将逐步介绍此过程：

- 1. 右键单击 `Controllers` 文件夹，然后选择“添加” > “新建项”。在“添加新项”对话框中，选择 Web API 控制器类。图 19.5 显示了一个示例。请注意对话框左侧已选择 ASP.NET 5。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_940_0.png)

## 图 19.5 从“添加新项”对话框中选择 Web API 控制器类。

- 2. 将文件命名为 `CustomerController`，然后单击“添加”按钮。
Visual Studio 将代表您创建一个 `controller` 类，专门为 Web API 配置。清单 19.2 显示了一个示例。有几点需要注意。首先，请注意此类继承自新的 `Microsoft.AspNet.Mvc.Controller`（而非之前的命名空间 `System.Web.Http.ApiController`）。此外，请注意该类为 `Get`、`Post`、`Put` 和 `Delete` 提供了默认方法存根。最后，请注意类顶部的 `Route` 特性。这控制 URL 如何路由到控制器及其方法（稍后将详细介绍）。

## 清单 19.2 默认 Web API 控制器模板类

[单击此处查看代码图像](#)

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNet.Mvc;

namespace WebApiService.Controllers
{
    [Route("api/[controller]")]
    public class CustomerController : Controller
    {
        //GET: api/values.
        [HttpGet]
        public IEnumerable<string> Get()
        {
            return new string[] { "value1", "value2" };
        }

        //GET api/values/5.
        [HttpGet("{id}")]
        public string Get(int id)
        {
            return "value";
        }

        //POST api/values.
        [HttpPost]
        public void Post([FromBody]string value)
        {
        }

        //PUT api/values/5.
        [HttpPut("{id}")]
        public void Put(int id, [FromBody]string value)
        {
        }

        //DELETE api/values/5.
        [HttpDelete("{id}")]
        public void Delete(int id)
        {
        }
    }
}
```

下一步是在这些存根方法内部编写代码，以处理客户请求并返回相应结果。就像 MVC 应用程序一样，可以通过寻址 URL 并在请求中作为查询字符串传递参数来调用这些方法。响应将作为 HTTP 响应消息的正文发送（稍后将详细介绍所有这些内容）。在编写这些方法之前，有必要再多了解一些关于使用 ASP.NET 5.0 编写的 HTTP 服务的信息。

HTTP Web 服务利用标准 HTTP 动词 GET、PUT、POST 和 DELETE。这些 HTTP 动词指示所需的 HTTP 操作。例如，如果用户正在请求页面，浏览器会向服务器发出 HTTP GET；如果用户向页面发布数据，浏览器会发出 HTTP POST。服务的工作方式相同：调用客户端发出 HTTP 请求（GET、POST 等）。请求通过路由映射到您的代码（稍后将详细介绍）。然后，您的代码将 HTTP 结果作为响应返回。

## 注意

仅使用 GET 和 POST 即可满足所有 Web 服务需求。事实上，许多拥护者支持这种方法。曾几何时，并非所有浏览器和企业防火墙都允许使用 PUT 和 DELETE。（所有现代浏览器都允许。）本章利用所有这些 HTTP 动词，因为 Microsoft 的模板也是如此。事实上，您可以将方法装饰为接受两个动词（例如 POST 和 DELETE）。

您使用特性将适当的 HTTP 动词装饰到控制器中的方法。这样 ASP.NET 就可以适当地路由请求。以下概述了这些特性及其用法：

- ▶ [HttpGet]—指示数据请求，用于检索单个对象实例（通常为 JSON 消息）或对象列表。
- ▶ [HttpPost]—当您打算向现有 URL/服务发布数据时，将方法标记为 HttpPost。该方法将接收提交的数据，您可以在方法中按需使用它（通常是向模型中添加或更新一项）。
- ▶ [HttpPut]—可像 POST 一样使用（向服务器发送数据）。请注意，在模板（清单 19.2）中，它被用作 CRUD（创建、读取、更新和删除）操作。但是，PUT 动词更多地是 HTTP 标准的一部分。PUT 本意是用于访问不存在的资源（例如页面或图像）。如果找不到，PUT 将在服务器上创建该资源（从而形成 URL）。如果找到，PUT 只是替换该资源。如果这能让代码更清晰，您仍然可以使用 PUT 执行 CRUD 更新。但是，您也可以直接使用 POST。
- ▶ [HttpDelete]—用于指示模型中的某一项应被删除。

> **注意**
> 
> 如果您使用过早期版本的 ASP.NET Web API，您会回忆起方法主要基于方法命名约定映射到 HTTP 动词。例如，您会编写 GetCustomer() 或 PostCustomer()。使用特性装饰方法是可选的。使用 ASP.NET 5.0 Web API 时，需要使用特性将 HTTP 动词映射到方法名称（至少在编写本书时使用的版本中是如此）。

使用这些基于 HTTP 动词的特性可使您的服务与 HTTP 规范清晰对齐，并使代码意图明确。这使代码更易于理解和使用。让我们来看看编写一些用于访问 Customer 模型的服务方法。

> **提示**
> 
> 构建 Web 服务时，最好将功能分组到粗粒度接口中。您不希望 Web 方法执行多个细粒度操作，例如设置属性。这种频繁交互的特性在跨 Internet 通信时可能代价高昂。
> 
> 当然，这种方法也与大多数面向对象的应用程序设计相悖。因此，使用代理对象将围绕业务对象的操作捆绑在一起是理想的。业务对象被序列化并通过网络传输。在另一端，它可以被反序列化，然后以进程内方式进行处理（在这种方式下，频繁调用并不代价高昂）。

