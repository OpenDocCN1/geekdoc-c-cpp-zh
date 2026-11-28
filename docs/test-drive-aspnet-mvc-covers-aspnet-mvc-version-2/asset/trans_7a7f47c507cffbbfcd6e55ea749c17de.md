

![](img/320cd084e0bdaf97366e27906718bb67_44_0.png)

图 3.8: 待办事项现在以列表形式显示在 Index.aspx 页面上。

## 3.3 创建待办事项

我们的列表中已有几个待办事项，但若要让列表有用，我们需要能够向其中添加项目。与列出模型不同，创建是一个两步过程。第一步是发送 HTTP GET 请求以加载创建页面。第二步是发送 HTTP POST 请求，将填写好的模型发送回服务器以保存。

将用户带到创建页面是第一步。我们需要编写一个测试，以断言当请求 Create() 操作时，它会加载 Create.aspx 视图：

```
Download gettingorganized/TodoControllerTest.cs
[Test]
public void Should_Load_Create_View()
{
    var viewResult = (ViewResult) new TodoController().Create();
    Assert.AreEqual(string.Empty, viewResult.ViewName);
}
```

由于这是一个 ViewResult 且没有模型，我们只需检查该操作是否调用了正确的视图。在第 6 行，我们断言视图名称已正确重定向到 View/Todo/Create.aspx。

## ReSharper 技巧：神奇按键

如果你只想学习一个 ReSharper 快捷键，那非 Alt+Enter 莫属。Alt+Enter 不仅用于修复编译器错误。这个被亲切地称为“神奇按键”的快捷键能提高工作效率。使用该快捷键时，ReSharper 会弹出一个下拉列表，列出你可能想要执行的常见操作，例如将方法从 public 改为 private，或为变量生成 null 检查。你还可以用它来提示代码约定，例如将局部强类型变量定义替换为 var 关键字。

通常情况下，这类测试帮助不大，因为它在测试一个 MVC 约定。这个约定奇怪的地方在于，当遵循约定时，MVC 的 viewResult.ViewName 属性显示的是空字符串，而不是 View/Todo/Create.aspx 视图的实际路径。如果我们要指向一个像 CreateTodoWithOtherBits.aspx 这样毫无意义的视图，那么这个测试就更有意义了。我们在这里进行测试是为了完整性，并展示如何操作。现在让我们让测试通过：

Download gettingorganized/TodoController.cs

```
// GET: /Todo/Create

public ActionResult Create()
{
    return View();
}
```

由于我们使用 MVC 模板向导自动生成了方法存根，此实现非常简单。默认情况下它将通过我们的测试。此操作仅将结果定向到 Create.aspx 视图。它通过约定来实现，即发送与控制器和操作同名的视图。如果我们要将其发送到我们虚构的 CreateTodoWithOtherBits.aspx，则可以通过调用 View("CreateTodoWithOtherBits") 来实现。

进入第 2 步，让我们编写一个测试，以断言我们可以向列表中添加项目。请记住：我们的第一个任务是让代码能够编译且测试失败。

```
[Setup]
public void setup()
{
    Todo.ThingsToBeDone = new List<Todo>
    {
        new Todo {Title = "Get Milk"},
        new Todo {Title = "Bring Home Bacon"}
    };
}

[Test]
public void Should_Add_Todo_Item()
{
    var todo = new Todo {
        Title = "Learn more about ASP.NET MVC Controllers" };
    var redirectToRouteResult =
        (RedirectToRouteResult) new TodoController().Create(todo);

    Assert.Contains(todo, Todo.ThingsToBeDone);
    Assert.AreEqual("Index",
        redirectToRouteResult.RouteValues["action"]);
}
```

在这里，我们创建一个新的 Todo 模型，并调用控制器上的 Create() 方法。测试第 22 行断言集合 ThingsToBeDone 现在包含新项目。编译器报错，称签名 Create(Todo item) 不存在。让我们继续创建一个。我们还需要将 System.Web.Routing 添加到项目引用中，才能让这段代码编译通过。

我们目前使用一个静态的 Todo 项列表（关于 NHibernate 我们要等到第 8 章“持久化你的模型”，第 172 页才会学到）。这意味着我们需要在第 1 行引入带有 [Setup] 特性的设置夹具。该特性告诉 NUnit 在每个 [Test] 之前运行一个方法。我们希望此设置在每个测试之前运行，因为它会将静态列表重置为初始状态。

同样，另一个名为 [TearDown] 的特性会在每个 [Test] 之后运行。[Setup] 和 [TearDown] 都能帮助我们确保单元测试不受前一个测试的副作用影响，例如在创建、更新或删除的情况下。我们通过将 ActionResult 转换为 RedirectToRouteResult 并检查其集合内容（在第 22 行）来断言操作重定向已发生。

RedirectToRouteResult 对象包含一组用于路由请求的值。请记住，MVC 使用的格式是 http://localhost/controller/action。RouteValues 集合以键值对关系包含所有这些信息。RouteValues["action"] 为我们提供 URL 的 (action) 段。MVC 框架使用这些信息将浏览器重定向（这将在第 5.1 节“IControllerFactory：控制器诞生之地”，第 98 页中详细说明）。

现在我们有一个失败的测试，并且需要让它编译通过。我们将通过在 TodoController 中添加一个名为 Create() 的新操作来实现这一点：

```
// POST: /Todo/Create

[HttpPost]
public ActionResult Create(Todo todo)
{
    try
    {
        // TODO: Add insert logic here

        return RedirectToAction("Index");
    }
    catch
    {
        return View();
    }
}
```

我们已将 Create(FormCollection collection) 签名的实现复制到我们的 Todo 签名中。在此版本中，MVC 默认生成带有 FormCollection 参数的控制器，用于检索模型对象。相反，我们将使用模型绑定，这是 MVC 的一个酷炫功能，它直接使用模型本身作为方法参数。你将在稍后的第 4.2 节“使用 FormCollection 和 TempData 对象”，第 77 页中看到 FormCollection 签名的示例。

为了让应用程序正常工作，我们需要删除 Create() 方法的 FormCollection 签名。否则，MVC 会报告引用不明确的错误。你还会注意到，MVC 生成了一个 try-catch 块来吞掉所有异常。请不要在生产代码中这样做，因为当抛出异常时，这会使得很难找出出了什么问题（参见对页的 Joe Asks...）。

请注意，我们在第 3 行添加了一个特殊的特性 [HttpPost]。这是一个操作筛选器，在第 5.1 节“使用操作筛选器扩展操作”，第 94 页中有介绍。这个操作筛选器告诉 MVC 框架仅允许 HTTP POST 方法（我们将在第 10 章“构建 RESTful Web 服务”，第 210 页中详细讨论其他 HTTP 方法）。这将消除

## 为什么吞掉异常是不好的？

如果抛出任何错误（例如数据库错误），带有全能捕获的 try-catch 块会隐藏该错误，并假装一切正常。Create、Edit 和 Delete 的生成存根在抛出任何错误时都会渲染一个视图。这很糟糕，因为在这些操作中，当模型可能未正确加载时，它会尝试渲染 Index.aspx 页面。这会导致难以理解的堆栈跟踪，例如视图中某处出现 NullPointerException，而错误实际上早在那之前就已发生。

```
try
{
    // TODO: Add insert logic here
    return RedirectToAction("Index");
}
catch
{
    return View();
}
```

捕获异常是件好事；只是不要吞掉所有异常。最佳实践是为所有 catch 块配备一个类型化的异常，如下所示：

```
catch(SomeException e)
{
    //do something with exception
}
```

稍后在第 6.4 节“使用 ModelStateDictionary 添加验证”，第 143 页中，你将学习如何使用 if-else 而不是 try-catch 块。

歧义，因为存在多个 Create() 方法签名。没有任何参数的签名——即 Create()——是映射到首次加载创建页面的操作。测试可以编译但会失败。这完成了 TDD 循环的第二步：编写一个失败的测试。

让测试通过很简单，只需在控制器的集合中添加变量 todo：

Download gettingorganized/TodoController.cs

```
// POST: /Todo/Create

[HttpPost]
public ActionResult Create(Todo todo)
{
    try
    {
        Todo.ThingsToBeDone.Add(todo);
        return RedirectToAction("Index");
    }
    catch
    {
        return View();
    }
}
```

这里我们只是在第 8 行将参数添加到 Todo.ThingsToBeDone。你将在单元测试运行器输出中看到前面代码的积极影响。测试现在通过了。

现在是检查我们成果的好时机。但是，我们还没有生成视图来查看它。让我们右键单击控制器代码并选择“添加视图”。这次我们将使用 Create 模板创建一个类型为 Todo 的视图。该模板生成以下代码：

Download gettingorganized/Create.aspx

<h2>Create</h2>

<% Html.ValidationSummary("Create was unsuccessful.
Please correct the errors and try again") %>

<% using (Html.BeginForm()) {%>
<fieldset>
<legend>Fields</legend>
<div class="editor-label">
<% = Html.LabelFor(model => model.Completed) %>
</div>
