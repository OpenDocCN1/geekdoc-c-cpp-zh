

else
{
    //Get next customer id for collection.
    customer.Id = 1 + _customers.Max(x => (int?)x.Id)
    ?? 0;

    _customers.Add(customer);

    //Send 201 - created code.
    Context.Response.StatusCode = 201;
}

Post 方法使用 HTTP POST 动词；因此，您需要一个能够向服务器发送 POST 请求的客户端来调用该方法。这可能是一个带有表单的网页（用于发布数据）、JavaScript、单元测试，或者能够发送 HTTP POST 的本机应用程序。Microsoft 还编写了一个默认的 ASP.NET Web API 帮助页面，您可以使用它来调用和测试您的服务，而无需编写额外代码。我们将在即将到来的章节中介绍这些客户端选项。

## 更新现有客户端 (HttpPut)

您可以使用 PUT 动词向服务器发送更新请求。在我们的示例中，这将是对现有客户端记录的更新。Web API 控制器模板假设采用这种方法。但是，请记住，PUT 并非专门为此目的而设计。相反，Web API 已将其采纳为一种可能的约定。您不需要使用 PUT 来处理更新。事实上，如果您正在编写网页表单，您将使用 HTTP POST 将数据更新到服务器（而不是 PUT）。

如果您打算为 Web API 使用 POST（而不是 PUT），您可以简单地更改方法签名，以同时包含 ID 和 Customer 实例（如清单 19.2 中模板所示的 PUT 方法签名）。或者，您可以使用清单 19.5 中创建的相同方法，但添加逻辑以检查给定对象上是否传递了有效 ID；如果是，则从 _customers 查找 Customer 实例并更新；如果不是，则创建一个新客户端。

在我们的示例中，我们将使用 PUT。清单 19.6 显示了该方法。稍后，您将看到如何使用 HttpClient 库调用 PUT 方法。

## 清单 19.6 使用 PUT 向客户端发送更新

单击此处查看代码图像

```
//PUT api/customer/1 to update a customer.
[HttpPut]
public void Put([FromBody]Customer customer)
{
    //Get customer to be updated.
    var customerToUpdate = _customers.FirstOrDefault(x
    => x.Id == customer.Id);

    if (customerToUpdate == null || !ModelState.IsValid)
{
  //Send 400 - bad request.
  Context.Response.StatusCode = 400;
}
else
{
  //Simulate updating the customer values.
  customerToUpdate.Name = customer.Name;
  customerToUpdate.Notes = customer.Notes;
  customerToUpdate.Email = customer.Email;
  customerToUpdate.OptInEmail = customer.OptInEmail;

  //Send 201 - created code.
  Context.Response.StatusCode = 201;
}
}
```

> **注意**
> 
> 您实际上可以指示一个允许多个 HTTP 动词访问的方法。为此，您使用特性类 AcceptVerbs 并传递您希望方法接受的动词。例如，这将使您能够在单个方法上同时接受 PUT 和 POST。

## 删除客户端 (HttpDelete)

要使用我们的服务删除项目，我们将利用 HTTP DELETE 动词。我们通过使用 HttpDelete 装饰方法来实现这一点。该方法接受一个 id 参数，以指示要删除的客户端。我们再次使用方法顶部的特性定义将参数约束为 int 值。剩下的就是在集合中查找客户端并将其删除。清单 19.7 显示了代码。请注意，代码不返回任何内容。相反，我们只是向响应添加适当的 HTTP 状态代码。当我们在即将到来的章节中创建服务客户端时，我们将了解如何调用此方法（连同 POST 和 PUT）。

## 清单 19.7 从集合中删除客户端的 Delete() 方法

单击此处查看代码图像

```
//DELETE api/customer/1.
[HttpDelete("{id:int}")]
public void Delete(int id)
{
  var customer = _customers.FirstOrDefault(x => x.Id
  == id);
  if (customer == null)
  {
    //Send 404 - not found.
    Context.Response.StatusCode = 404;
  }
else
{
    //Remove customer.
    _customers.Remove(customer);

    //Send 204 - no content (delete successful).
    Context.Response.StatusCode = 204;
}
}
```

## 了解服务路由

如您在 CustomerController 类中看到的 Get(id) 方法一样，ASP.NET Web API 中的服务方法是通过 URL 路由约定访问的。此约定的工作方式与 ASP.NET MVC 中的路由类似。最大的区别在于，Web API 利用 HTTP 动词来选择控制器中的适当操作。

将请求发送到您的网站，解析 HTTP 动词（GET、POST、PUT、DELETE），并通过路由引擎进行处理。路由引擎使用约定来查找您的控制器，并根据动词和参数将请求映射到适当的操作方法。请记住，我们使用特性 [Route("api/[controller]")] 在类顶部为 CustomerController 类设置了路由。这是 Web API 的默认约定。

构造中的 api/ 部分是一个约定，指示此请求是用于服务的。路由定义中的 [controller] 部分用于根据 URL 查找您的控制器。在您一直在创建的示例中，这是 customer。（单词 controller 不是必需的。）然后，您可以将参数值追加到请求中，例如 /api/customer/1。

ASP.NET 使用路由中的 api/ 部分以避免与其他控制器发生冲突。例如，您可能希望将 /customer/1 的请求路由到网页以显示客户端（其中客户端 id=1）。这样，同一域上的 /api/customer/1 请求就可以通过您的 API 处理客户端数据交互。当然，如果您不喜欢此约定，这很容易更改。只需将服务控制器路由特性标记为 [Route("[controller]")]；这将消除约定中的 api/ 部分。

## 在路由中包含操作

有时，您的服务包含多个定义，它们使用相同的 HTTP 动词并接受相同的参数类型。例如，您可能在同一服务控制器中拥有 GetCustomer(int id) 和 GetCustomerOrder(int id)。在这种情况下，使用默认路由约定 api/[controller] 会导致错误，因为请求是歧义的且无法满足。图 19.10 显示了浏览器中的错误。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_951_0.png)

图 19.10 同一控制器中的两个服务方法具有相同的 HTTP 动词和参数会导致服务器错误（除非您更改路由约定以包含操作）。

您可以通过更改路由约定以包含操作方法来解决此问题。您可以通过编辑类顶部的 `Route` 特性来实现此目的，如下所示：`[Route("api/[controller]/[action]")]`。这将更改约定以要求操作名称。

请注意，路由现在映射到您的方法名称。ASP.NET Web API 还允许您控制路由的操作名称。要更改操作名称（而无需重命名方法），您可以添加 `ActionName` 特性类。例如，您可以为 `GetCustomer` 方法使用 `[ActionName("Get")]`，为 `GetCustomerOrder` 方法使用 `[ActionName("GetOrder")]`。这样会更改您的 URL 路由；现在要获取客户端，您将调用 `/api/customer/get/1`。

## 消费 ASP.NET Web API 服务

ASP.NET Web API 服务可以被任何能够使用 HTTP 的客户端消费。这意味着其他网站以及本机客户端应用程序。在网站的情况下，您可以使用标准 HTTP `GET` 和 `POST` 消息来使用该服务。通常，您会使用 JavaScript 和辅助库 jQuery 来完成此操作。此辅助库简化了向服务发送请求和接收响应消息的过程。

对于 iOS、Android 和 Windows 等本机客户端，您使用 HTTP 框架类库。在 Windows 中，这是 `System.Net.Http` 命名空间（或 DNX Core 5.0 内的 `Microsoft.Net.Http`）和 `HttpClient` 类。此框架让您可以轻松地向 HTTP 服务发出请求并使用结果。本节将讨论使用 jQuery 和 `System.Net.Http` 访问 Web API 服务。

