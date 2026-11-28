

<head>
<!-- omitted other scripts -->
<link href=".../Content/colorpicker.css"
rel="Stylesheet" type="text/css" />
<script type="text/javascript"
src="<%=ResolveUrl("~/Scripts/jquery-1.4.1.js") %>"
</script>
<script type="text/javascript"
src="<%=ResolveUrl("~/Scripts/colorpicker.js") %>"
</script>
<asp:ContentPlaceHolder ID="Head" runat="server" />
</head>

暂时将它们复制到剪贴板。几分钟后，当我们将整个模板移过来后，你会把它们粘贴回来。移过模板意味着覆盖以下文件：

- Site.Master 放入 Views/Shared 目录。
- Site.css 和三个图片文件放入 Content 目录。
- MenuItemHelper 放入 ViewHelpers 目录。

将所有文件复制并包含到我们的 Visual Studio 解决方案中后，我们将旧母版页的内容粘贴回新的 Site.master。我们还对其进行微调，使其能与我们的应用程序配合使用：

```
<%@ Master Language="C#"
Inherits="System.Web.Mvc.ViewMasterPage" %>
<%@ Import Namespace="Helpers" %>
<!DOCTYPE HTML PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<meta http-equiv="Content-Type"
content="text/html; charset=iso-8859-1" />
<link href="<%=ResolveUrl("~/Content/colorpicker.css") %>"
rel="Stylesheet" type="text/css" />
<link href="<%=ResolveUrl("~/Content/Site.css") %>"
rel="Stylesheet" type="text/css" />
<link href="<%=ResolveUrl("~/Content/colorpicker.css") %>"
rel="Stylesheet" type="text/css" />
<script type="text/javascript"
src="<%=ResolveUrl("~/Scripts/jquery-1.4.1.js") %>"></script>
<script type="text/javascript"
src="<%=ResolveUrl("~/Scripts/colorpicker.js") %>"></script>
<asp:ContentPlaceHolder ID="Head" runat="server" />
</head>

<body>
<div class="page">
<div id="header">
<div id="title">
<h1>Get Organized</h1>
</div>

<div id="logindisplay">
<% Html.RenderPartial("LogonUserControl"); %>
</div>

<div id="menucontainer">
<ul id="menu">
<li>Html.MenuItem("Home", "Index", "Home")%</li>
<li>Html.MenuItem("My Todos", "Index", "Todo")%</li>
<li>Html.MenuItem("Thoughts", "Index", "Thought")%</li>
<li>Html.MenuItem("Process Thoughts", "Process Thoughts", "Thought")%</li>
</ul>
</div>

<div id="main">
<asp:ContentPlaceHolder ID="MainContent" runat="server" />

<div id="footer">
GetOrganized &copy; Copyright 2010
</div>
</div>
</div>
</body>
</html>
```

首先，我们要确保将内容粘贴在第 16 行 ID 为 TitleContent 的 ContentPlaceHolder _上方_。将其放在上方，以便放在 head ContentPlaceHolder 中的任何 jQuery 都能正确执行。然后，在第 21 行将此占位符重命名为 head，以确保我们现有的视图继续正常工作。我们在第 29 行用 GetOrganized 替换每个页面的默认标题。MenuItemHelper（生成链接菜单）是我们从该模板中获得的另一个酷功能。我们可以在第 38 行将现有控制器的所有链接添加到菜单中。网站现在看起来很漂亮，如下一页的图 6.3 所示。

![](img/320cd084e0bdaf97366e27906718bb67_130_0.png)

图 6.3：应用 ASP.NET 设计大约需要五到十分钟，效果显著。

在继续之前，让我们通过修改 View/Home/Index.aspx 来美化我们网站的主页。我们希望在页面上添加一些更明显的链接，以便用户可以快速链接到他们的待办事项列表、想法创建或处理想法页面。为此，我们将介绍 ActionLink() HTML 辅助方法。要在主页上呈现链接，我们执行以下操作：

```
Download views/index.aspx
Line 1
<asp:Content ID="indexContent"
ContentPlaceHolderID="MainContent" runat="server">
<h2>Quick Links</h2>
<ul>
<li><%= Html.ActionLink("My Todos",
"Index", "Todo") %></li>
<li><%= Html.ActionLink("Input Your Thoughts",
"Create", "Thought") %></li>
<li><%= Html.ActionLink("Process Thoughts into Todos",
"Process", "Thought") %></li>
</ul>
</asp:Content>
```

请注意，我们如何使用 ContentPlaceHolderID="MainContent" 来封装整个视图。它将在定义 ContentPlaceHolder 的母版页内呈现。在第 5 行，我们使用方法 Html.ActionLink(string linkText, string actionName, string controllerName) 来呈现三个指向 GetOrganized 常用功能的链接。我们还删除了指向 http://asp.net/mvc 的链接，以使网站看起来更完整（下一页的图 6.4）。

![](img/320cd084e0bdaf97366e27906718bb67_131_0.png)

图 6.4：视图可以在 Html.ActionLink 的帮助下呈现链接。

现在我们来处理每个 Web 应用程序的一个关键功能：字段验证。我们需要确保最终用户正确地将待办事项输入到 GetOrganized 中。有效的数据至关重要，但在 Web 应用程序开发中常常被低估。幸运的是，MVC 在这方面为我们提供了帮助。

## 6.4 使用 ModelStateDictionary 添加验证

验证最终用户输入几乎发生在 Web 应用程序的每个页面上。有时我们希望确保密码不包含特殊字符。其他时候，我们希望确保电话号码符合特定格式（例如 xxx-xxxx）。由于这是一项非常常见的操作，MVC 通过 ModelStateDictionary 类提供了一种简单的方法来验证模型对象。任何不符合我们定义的规则的条目都会将特定错误添加到字典中。然后，该字典可供视图呈现。我们最初在第 3.3 节“创建待办事项”（第 56 页）的视图中见过验证，在那里我们看到了 Html.ValidationSummary 标记。该标记显示存储在 ModelStateDictionary 中的所有验证错误的摘要。让我们通过在我们的 Todo 中应用验证逻辑来学习如何使用这个类。我们将确保 Title 最多可以为二十五个字符长。

验证逻辑存在于模型中。在此示例中，Todo 的 Title 需要简洁。我们创建 Validatable 接口，并将其应用于任何需要验证的模型。

```
// a marker for Models that can be validated
public interface IValidatable
{
    void Validate(ModelStateDictionary state);
}
```

该接口只有一个方法，Validate(ModelStateDictionary state)，当我们将其应用于 Todo 类时，其中包含特定的验证。我们将此类保存到 Web 项目的 Models/Validation 目录中，以便将其与实际模型类分开。让我们编写一个测试来检查 Todo 上的验证逻辑：

```
[TestFixture]
public class TodoTest
{
    [Test]
    public void Title_length_Should_Be_To_Maximum_Of_25_Characters()
    {
        Todo longTodo = new Todo { Title="123456789ABCDEF123456789ABCDEF" };
        Todo twentyFiveCharacterTodo =
            new Todo { Title="123456789ABCDEF1234567" };
        Todo shortTodo = new Todo { Title="1234" };

        Assert.IsFalse(IsValid(longTodo));
        Assert.IsTrue(IsValid(twentyFiveCharacterTodo));
        Assert.IsTrue(IsValid(shortTodo));
    }

    private bool IsValid(IValidatable toValidate)
    {
        ModelStateDictionary state = new ModelStateDictionary();
        toValidate.Validate(state);
        return state.IsValid;
    }
}
```

此测试涵盖三种场景：太大（longTodo）、刚好（twentyFiveCharacterTodo）和较小（shortTodo）。设置数据后，我们在第 13 行运行第一个断言，它会调用第 18 行上的私有方法 IsValid(IValidatable toValidate)。然后，我们在第 22 行调用 ModelStateDictionary 属性 IsValid()，以查看我们刚刚验证的模型中是否有任何错误。一旦我们将 IValidatable 添加到 Todo，这将为我们提供一个适当的失败测试。

现在让我们使其通过：

```
Download Views/Todo.cs

public class Todo : IValidatable
{
    public string Title { get; set; }

    public void Validate(ModelStateDictionary state)
    {
        if (Title.Length > 25)
            state.AddModelError("Title",
                "Name must not exceed 25 characters");
    }
}
... omitted rest of class ...
```

首先，我们在第 5 行实现 IValidatable 接口并执行我们的验证。我们只有一个验证，即检查 Title 的长度不超过二十五个字符。如果此验证失败，我们在第 9 行通过其 AddModelError(string propertyThatIsValidated, string errorMessage) 向 ModelStateDictionary 添加一个错误。当我们开始添加更多验证时，我们可以不依赖 IsValid，而是检查我们期望抛出的错误消息是否存在。此测试现在已通过，我们准备继续修改 TodoController 以检查模型是否有效。我们向 TodoControllerTest 测试夹具添加一个测试来以测试驱动的方式实现此功能：

```
Download Views/TodoControllerTest.cs

[Test]
public void Should_Display_Errors_When_Todo_Is_Not_Valid()
{
    var invalidTodo =
        new Todo { Title = "123456789ABCDEF123456789ABCDEF" };

    var modelState = todoController.Create(invalidTodo).
        AssertViewRendered().ViewData.ModelState;

    Assert.IsTrue(
        modelState.ContainsKey("Title length must be between 0 and 25"));
}
```

这里我们只是希望在验证失败时，Create() 操作再次呈现 Create.aspx 页面。我们断言带有键 Title 的错误在 ModelState 中。这种在 ModelState 中搜索键是否存在的风格在我们独立单元测试其他验证时很有帮助，例如，当我们检查 Color 只输入十六进制值时。

