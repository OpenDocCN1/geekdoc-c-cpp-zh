

例如，当出版日期不能超出当前日历日期超过 180 天时，可以在 Create 方法中添加以下检查：

```csharp
[HttpPost]
public ActionResult Create(Book newBook)
{
    if (newBook.Published != null &&
        (newBook.Published.Value - DateTime.Now).TotalDays > 180)
    {
        ModelState.AddModelError("Published",
            "A future publication date cannot be ahead more than 180 days");
    }

    if (ModelState.IsValid)
    {
        try
        {
            using (var context = new AcmeLibraryDataEntities())
            {
                context.AddToBooks(newBook);
                context.SaveChanges();
                return RedirectToAction("Index");
            }
        }
        catch (Exception)
        {
            return View(newBook);
        }
    }
    return View(newBook);
}
```

如您所见，验证检查在检查 ModelState.IsValid 之前进行。

## 显示验证问题

默认情况下，使用 Add View 命令生成的视图包含一个验证摘要占位符，如以下代码片段（Create.aspx）所示：

```aspx
<asp:Content ID="Content2" ContentPlaceHolderID="MainContent" runat="server">
<h2>Create</h2>
<% using (Html.BeginForm()) %>
<%
<fieldset>
<legend>Book Attributes</legend>
<div class="editor-label">
<%: Html.LabelFor(model => model.Author) %>
</div>
<div class="editor-field">
<%-- ... --%>
</fieldset>
<% } %>
<div>
    <%: Html.ActionLink("Back to List", "Index") %>
</div>
</asp:Content>
```

传递给 Html.ValidationSummary 的 true 参数会阻止显示属于模型属性的验证错误。将其更改为 false 并添加可选消息以显示验证信息摘要：

```aspx
<%: Html.ValidationSummary(false, "There are some invalid input data:") %>
```

现在，当您生成并运行 AcmeLibrary 时，可以看到在提供无效书籍属性时 Create 操作的工作方式。图 18-23 显示了几个验证错误。

![](img/82380937858cf194794c233587bd3c1e_842_0.png)

图 18-23：Create 视图中显示的验证错误

您会看到无效属性被标记为带有阴影背景，并且验证摘要中重复显示一条消息。

## 管理业务规则

您最近添加的未来出版日期检查是一条规则，也应该在 Edit 操作中检查。一种选择是将验证代码复制并粘贴到 Edit 方法中。但是，当您需要检查许多规则时，可能会感到困惑并忘记在 Create 和 Edit 操作中检查每条规则。最佳解决方案是将验证提升到模型级别。

解决这个问题有几种方法，具体取决于您打算在应用程序中使用的架构模式——以及风格。以下是一种解决方案，它向 Book 实体类添加了一个验证方法：

向 Models 文件夹添加一个名为 BookValidation.cs 的新文件。使用 Validate 方法扩展 Book 实体类，如清单 18-18 所示。

## 清单 18-18：BookValidation.cs

```csharp
using System;
using System.Web.Mvc;

namespace AcmeLibrary.Models
{
    public partial class Book
    {
        public void Validate(ModelStateDictionary modelState)
        {
            if (Published != null &&
                (Published.Value - DateTime.Now).TotalDays > 180)
            {
                modelState.AddModelError("Published",
                    "A future publication date cannot be ahead more than 180 days");
            }
        }
    }
}
```

代码文件 [BookValidation.cs] 可在 Wrox.com 上下载

这段代码非常简单，现在您可以在 Create 和 Edit 操作中调用 Validate：

```csharp
[HttpPost]
public ActionResult Create(Book newBook)
{
    newBook.Validate(ModelState);
    if (ModelState.IsValid)
    {
        // ...
    }
    return View(newBook);
}
```

```csharp
[HttpPost]
public ActionResult Edit(Book editedBook)
{
    editedBook.Validate(ModelState);
    if (ModelState.IsValid)
    {
        // ...
    }
    return View(editedBook);
}
```

## 客户端验证

在许多情况下，大多数简单的验证规则可以在客户端检查，而无需往返服务器。在 MVC 2 中使用基于 JavaScript 的客户端验证非常简单。当您创建 ASP.NET MVC 2 Web 应用程序时，所需的 JavaScript 文件已复制到 Scripts 文件夹。您可以轻松地将客户端验证支持添加到视图中。例如，您可以修改 Create.aspx 文件的主要内容，如以下代码片段所示：

```aspx
<asp:Content ID="Content2" ContentPlaceHolderID="MainContent" runat="server">
<script src="<%=Scripts/MicrosoftAjax.js %>" type="text/javascript"></script>
<script src="<%=Scripts/MicrosoftMvcValidation.js %>" type="text/javascript"></script>
<% Html.EnableClientValidation(); %>
<h2>Create</h2>
<% using (Html.BeginForm()) {
 (%>
<fieldset>
<legend>New Book Attributes</legend>
<div class="editor-label">
<%= Html.LabelFor(model => model.Author) %>
</div>
<div class="editor-field">
<% // Other fields are omitted from this listing -->
</fieldset>
<% } %>
<div>
<%= Html.ActionLink("Back to List", "Index") %>
</div>
</asp:Content>
```

您只需添加两个 <script> 标签并使用 <% Html.EnableClientValidation %> 标签。下次运行应用程序时，由 Book 元数据定义的模型规则将在客户端进行验证。

但是，使用客户端验证时，有两件重要的事情您应该注意：

- 您在服务器端显式实现的自定义验证代码（例如，检查未来出版日期的规则）不会在客户端检查——因此其失败也不会在客户端指示。当客户端验证规则成功时，模型数据会发送到服务器，服务器端验证将在那里进行。
- 即使您在客户端实现了所有验证，也不能仅信任客户端验证。健壮的业务逻辑还应在服务器（服务）端检查所有业务规则。

## UI 自定义

Add View 命令（可在代码编辑器的上下文菜单中或从解决方案资源管理器中使用）可帮助您在几秒钟内生成视图。此视图可能简短、简单且易于使用，但不一定是您希望放入应用程序正式版本的视图。ASP.NET MVC 2 框架为您提供了许多方式，根据您的风格并使用您公司或客户的标准设计来定义 UI。

在 Views/Shared 文件夹中，您可以看到 Site.Master 页面和 Content 文件夹包含 Site.css 文件。您可以使用与任何其他 ASP.NET 应用程序相同的技术，通过更改/添加母版文件和 CSS 文件来更改应用程序的整体外观。由于这些文件结构清晰，经验丰富的 Web 设计师可以为您的 MVC 2 应用程序创建出色且吸引人的网站。

但是，还有其他一些方法可以轻松自定义应用程序中的视图。

## 使用模板化帮助程序

MVC 2 有一个名为模板化帮助程序的新功能，这可能是对开发人员生产力最重要的新功能。本章前面，在视图的源代码清单中，您看到了几个未在那里解释的呈现标记，例如以下标记：

```aspx
<%: Html.BeginForm() %>
<%: Html.LabelFor(model => model.Author) %>
<%: Html.TextBoxFor(model => model.Title) %>
<%: Html.ValidationMessageFor(model => model.Title) %>
<%: Html.ActionLink("Back to List", "Index") %>
```

LabelFor、TextBoxFor 和其他方法调用的那个神奇 HTML 对象定义在视图派生自的 System.Web.Mvc.ViewPage 类中。其类型是 HtmlHelper，它具有许多方法和扩展方法（定义在大约十几个类中）。借助这些扩展，您可以摆脱自行创建 HTML 标签。实际上，这些 HtmlHelper 方法可为您提供以下服务：

- 它们知道如何为本机或复合 HTML 控件（包括其属性）生成 HTML 输出。
- 它们可以查询属于模型的元数据，并在生成视图代码时使用这些信息。

这些方法的工作方式比看起来稍微复杂一些。例如，LabelFor 方法接受一个将模型投影到属性的函数。在前面的代码片段中，一个 lambda 表达式

