

![](img/320cd084e0bdaf97366e27906718bb67_149_0.png)

图 7.1: 自动补全使搜索更具交互性。

## 其他有用的 jQuery 插件

自动补全、jQuery-UI 和 颜色选择器（第 4.3 节，使用 jQuery 添加一点色彩，第 80 页）只是数百种有用 jQuery 插件中的三个。你可以使用插件来完成从创建 Ajax 请求到创建视觉效果惊人的特效等各种工作（参见下一页的图 7.2）。

插件很不错，但 MVC 还有更多功能也能帮我们节省时间和减少重复。欢迎来到 MVC 部分视图的世界。

### 7.3 使用部分视图减少重复

由于优雅降级的概念，我们最终会在两个不同的页面上拥有完全相同的视图代码。部分视图有助于使用 Ajax 解决这个问题。

部分视图就像是视图片段。对于来自传统 ASP.NET 背景的开发人员来说，部分视图可比拟于用户控件。它们允许我们编写一段视图一次，并在多个视图中重复使用。我们已经在使用一个部分视图，即 View/Shared 目录下的 LogOnUserControl.ascx。该部分视图渲染用户的名字或注册和登录链接，并且由于它在每个页面上都被使用，因此在 Site.Master 中引用。所有这些都减少了重复，并使维护我们的代码变得容易得多。

| 功能 | 插件名称 | URL |
| --- | --- | --- |
| 多文件上传 | Uploadify | http://www.uploadify.com/ |
| 无需单击提交即可编辑字段 | In-Line Text Edit | http://www.codenothing.com/archives/jquery/inline-text-edit/ |
| 拖放 | $.event.special.drag | http://blog.threedubmedia.com/2008/08/eventspecialdrag.html |
| 客户端验证 | jQuery Validation | http://bassistance.de/jquery-plugins/jquery-plugin-validation/ |

图 7.2: 按功能分类的 jQuery 插件

让我们来看看部分视图的实际应用。GetOrganized 的下一个功能是实际创建待办事项，而无需离开主 /View/Todo/Index.aspx 页面。如果我们不想重复自己（记住 DRY 原则！），最好从 /View/Todo/Create.aspx 的一部分创建一个新的部分视图。

## 重构以使用部分视图

要执行此重构，我们将把 Create.aspx 视图中的大部分视图代码移动到一个新的部分视图中。然后我们将在 Create.aspx 视图中渲染这个部分视图，一切看起来和工作方式都将与之前一样。

我们使用添加视图向导创建一个部分视图（图 7.3，第 164 页）。在向导中，你将选择第一个复选框，指示你想要

## 更强大的文本搜索

文本搜索可以说是企业对消费者（B2C）网站最重要的功能之一。想象一下亚马逊在让最终用户更容易找到书籍方面投入了多少。虽然在文本搜索方面我们可能永远不会拥有亚马逊或谷歌的资源，但我们可以使用几种工具来让我们更接近目标。

第一种，也是更传统使用的，是大多数关系型数据库（包括 Microsoft SQL Server）都有的全文索引。虽然结果相当不错，但这会对数据库造成很大的需求来管理这些索引。一个流行的替代方案是使用开源项目 Lucene。* Lucene 作为独立服务器管理文本搜索，因此从基础架构角度来看，这允许你随着基于文本的搜索增加而扩展更多 Lucene 服务器。Oren Eini 撰写了一篇关于如何将 NHibernate 与 Lucene 集成的文章，使我们同时拥有数据库和出色的文本搜索引擎的能力。†

- * http://lucene.apache.org/java/docs/index.html
- † http://ayende.com/Blog/archive/2007/03/18/Googling-your-entities-NHibernate+-Lucene-NET-Integration.aspx

来创建一个部分视图。值得注意的是，你也可以创建强类型的部分视图，但在此示例中，我们只是将它们从 Create.aspx 复制粘贴到我们新创建的 CreateElements.aspx 中。

```
Download ajax/CreateElements.aspx

Line 1 <%@ Control Language="C#" Inherits="System.Web.Mvc.ViewUserControl" %>
    <% using (Html.BeginForm()) { %>
    <fieldset>
        <legend>Fields</legend>
5    <div class="editor-label">
        <% = Html.LabelFor(model => model.Title) %>
    </div>
    <div class="editor-field">
        <% = Html.TextBoxFor(model => model.Title) %>
10    <% = Html.ValidationMessageFor(model => model.Title) %>
    </div>
    <input type="submit" value="Create" />
    </fieldset>
15 <% } %>
```

![](img/320cd084e0bdaf97366e27906718bb67_152_0.png)

图 7.3: 创建部分视图可帮助你减少重复标记。

在这里，我们将整个 HTML 标签移动到部分视图中，包括所有文本框、验证和提交按钮。部分视图的第 1 行指示它继承自 System.Web.Mvc.ViewUserControl。这是所有部分视图的基类。除了将 HTML 表单标签扩展为 id 为 CreateTodo 之外，我们没有更改任何其他代码。这允许我们使用 jQuery 拦截提交按钮单击事件，而是执行 Ajax 调用。但是，现在我们想要将 Create.aspx 恢复到以前的状态。

```
Download ajax/Create.aspx
Line 1
<asp:Content ID="Content2"
 ContentPlaceHolderID="MainContent" runat="server">

 <h2>Create Todo</h2>
 <%= Html.ValidationSummary() %>
 <% Html.RenderPartial("CreateElements"); %>

 <div>
 <%=Html.ActionLink("Back to List", "Index") %>
 </div>
</asp:Content>
```

渲染部分视图是通过 HTML 辅助方法 RenderPartial(指定 partialName) 在第 7 行完成的。请注意，我们没有指定部分视图的目录，例如 /View/Todo/CreateElements.ascx。相反，我们依赖 MVC 框架的视图引擎来代表我们执行此搜索。默认的 WebFormViewEngine 查找两个虚拟目录。第一个是调用视图的位置，在此例中为 /View/Todo，另一个是 /View/Shared。视图引擎是 MVC 框架中的另一个关键扩展点（下一页的 Joe Asks...）。

部分视图还可以将模型或其他视图数据作为参数，但在此示例中我们不需要这样做。如果你要渲染模型的详细信息部分（例如客户的地址），这很有用。这就是让我们的部分视图工作所需的全部内容。你可以按 F5 验证原始的 Create.aspx 仍然可以正常工作。接下来，让我们添加一些 Ajax。

## 使用 Ajax 创建新模型

由于我们已经提取了 CreateElements.ascx 部分视图，现在可以通过直接从 /View/Todo/Index.aspx 添加新待办事项来改善用户体验。你可以通过将部分视图添加到 /View/Todo/Index.aspx 的隐藏 div 标签中来实现这一点。

## Joe Asks...

### 何时使用不同的视图引擎？

有时转向 NHaml 或 StringTemplate 之类的东西只是个人偏好；但是，使用它们有一些明显的优势。首先，它们在代码行数上可以更加简洁。NHaml 中的相同视图可能会占用更少的空间，因为它提供了诸如自动终止标签末尾之类的约定。另一个优势是在视图中强制执行更少的逻辑。对于 StringTemplate，你没有可用的 if 或 else 语法，因此这迫使你将所有条件逻辑放在视图辅助方法中。

使用这些替代视图引擎之一或扩展它们来创建自己的视图引擎的最大缺点是支持。大多数主流 ASP.NET 开发人员对 Web Forms 视图引擎的熟悉程度远高于更奇特的 NHaml 或 StringTemplate。如果你的团队经验更丰富，并且你有信心为最终将支持你的应用程序的人员提供支持文档，那么使用自定义视图引擎可能是一个非常好的主意。

- + http://code.google.com/p/nhaml/
- ‡ http://code.google.com/p/string-template-view-engine-mvc/

我们将使用更多 jQuery 来根据用户的需要显示和隐藏部分视图：

Download: jqAjax/index.aspx

```
<asp:Content ID="Content1"
    ContentPlaceHolderID="head" runat="server">
<script type="text/javascript" language="javascript">
$(document).ready(function() {
    // omitted jQuery code from previous step
    $("#Create_Link").click(function() {
        $("#Create_Div").slideToggle("slow");
    });
    $("#Create_Link")[0].href = "#";
});
</script>
<asp:Content ID="Content2"
    ContentPlaceHolderID="MainContent" runat="server">
```

