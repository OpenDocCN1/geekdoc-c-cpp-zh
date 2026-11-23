

如果未找到任何产品，则使用 RedirectToAction() 方法，它的作用正如其名称所示——将用户重定向到另一个视图，在此例中为 Index 视图。

要添加新视图，右键单击 Details() 方法，如前所述，单击“添加视图...”菜单项。这次，为 Product 类创建一个带有 Details 视图内容的强类型视图，如图 42-13 所示。

现在运行应用程序时，您可以通过上一节添加的 Products 菜单项导航到产品列表，并查看任何项目的详细信息，如图 42-14 所示。

![](img/70ec1e507fa16a933b9a183760a019c9_1330_0.png)

![](img/70ec1e507fa16a933b9a183760a019c9_1330_1.png)

如果手动将 URL 编辑为不存在产品的 ID，则将被重定向到产品列表。

## 使用 Create() 添加项目

与创建新项目相关的有两个操作，当前在代码中定义如下：

```
public ActionResult Create()
{
    return View();
}
```

```
[AcceptVerbs(HttpVerbs.Post)]
public ActionResult Create(FormCollection collection)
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

其中第一个没有参数，仅重定向到创建视图，您可以像添加其他视图一样添加它（请记住在“添加视图”向导中将 View 内容值设置为 Create）。第二个用于在数据源中实际创建新项目，您需要自己实现它。

请注意，第二个 Create() 重载包含 AcceptVerbs 特性。这将 HTTP 动词限制为 POST，这很合理，因为创建项目时通常希望提交的信息比可以合理包含在 GET 请求 URL 中的信息要多。

您为第一个 Create() 方法创建的视图包含以下自动生成的代码：

```
<asp:Content ID="Content2" ContentPlaceHolderID="MainContent" runat="server">
<h2>Create</h2>
<%: Html.ValidationSummary(
    "Create was unsuccessful. Please correct the errors and try again.") %>
<% using (Html.BeginForm()) { %>
<fieldset>
<legend>Fields</legend>
<div class="editor-label">
    <label for="ProductId">
        ProductId</label>
    <%= Html.TextBox("ProductId") %>
    <%= Html.ValidationMessage("ProductId", "*") %>
</div>
<div class="editor-label">
    <label for="Name">
        Name:</label>
    <%= Html.TextBox("Name") %>
    <%= Html.ValidationMessage("Name", "*") %>
</div>
<div class="editor-label">
    <label for="Description">
        Description:</label>
    <%= Html.TextBox("Description") %>
    <%= Html.ValidationMessage("Description", "*") %>
</div>
<div class="editor-label">
    <label for="Cost">
        Cost:</label>
    <%= Html.TextBox("Cost") %>
    <%= Html.ValidationMessage("Cost", "*") %>
</div>
<p>
    <input type="submit" value="Create" />
</p>
</fieldset>
<% } %>
<div>
    <%=Html.ActionLink("Back to List", "Index") %>
</div>
</asp:Content>
```

这里包含了多个辅助方法来创建和编辑表单，您还可以看到数据模型是如何被查询以提取要使用的字段和所需验证的信息的。表单本身包含在以下代码块中：

```
using (Html.BeginForm())
{
    ...
}
```

此辅助方法创建一个使用标准 HTML `<input type="submit" />` 控件提交的表单，这会导致表单值被传递到操作方法。然后您可以访问这些值以添加新项目。

您可以删除以下代码段以删除产品 ID 的文本框，因为它是自动生成的：

```
<p>
    <label for="ProductID">
        ProductID:</label>
    <%= Html.TextBox("ProductID") %>
    <%= Html.ValidationMessage("ProductID", "*") %>
</p>
```

添加项目所需的代码如下：

```
[AcceptVerbs(HttpVerbs.Post)]
public ActionResult Create([Bind(Exclude = "ProductID")] Product productToCreate)
{
    try
    {
        if (!ModelState.IsValid)
        {
            return View();
        }

        entities.AddToProducts(productToCreate);
        entities.SaveChanges();
        return RedirectToAction("Index");
    }
    catch
    {
        return View();
    }
}
```

关于此代码块有几点需要注意。首先，请注意，您可以更改方法签名以接受强类型的 Product 值。在处理表单值集合时这更容易，但为了实现这一点，您需要排除 ProductID 字段，因为它不会被传递。Bind 特性可实现此目的。

接下来，请注意，名为 ModelState.IsValid 的属性用于检查传递给方法的模型是否有效，如果无效，该方法将简单地返回不带参数的创建视图。如果发生这种情况，将显示验证摘要和验证错误，如图 42-15 所示。

![](img/70ec1e507fa16a933b9a183760a019c9_1333_0.png)

图 42-15

如果没有错误，则通过 ADO.NET 实体框架定义的 AddToProducts() 方法添加新项目，页面重定向到列表视图，如下所示：

```
entities.AddToProducts(productToCreate);
entities.SaveChanges();
return RedirectToAction("Index");
```

这里需要注意的一个重要点是，验证可以通过前面章节介绍的数据注释来控制。大部分默认验证来自数据库中数据约束的自动应用，但您可能希望修改此行为。例如，您可以使用以下两个类限制产品名称的字符数：

```
using System.ComponentModel.DataAnnotations;
namespace PCSMMVCMagicShop.Models
{
    [MetadataType(typeof(ProductMetadata))]
    public partial class Product
    {
    }
}
```

```
using System.ComponentModel.DataAnnotations;

namespace PCSMMVCMagicShop.Models
{
    public class ProductMetadata
    {
        [StringLength(20)]
        public object Name { get; set; }
    }
}
```

代码片段 PCSMMVCMagicShop/Models/ProductMetadata.cs

创建不成功。请更正错误并重试。

* Name 字段必须是最大长度为 20 的字符串。

字段：
名称：
一个非常长的名称，实际上太长了 -

这将验证数据，如图 42-16 所示。

显然，控制器中需要使用的代码取决于您使用的模型，此选项可能并非始终可用，但在适当情况下非常有用。

您可能还希望编辑创建的视图以提供更有意义的文本，但创建的骨架适用于大多数需求。在此示例中，您可能希望更改表单标题和验证消息，并为项目描述提供更多空间。

图 42-16

## 使用 Edit() 编辑项目

编辑项目使用与创建新项目非常相似的代码。与其详细介绍如何操作，不如直接看看控制器中的代码：

```
public ActionResult Edit(int id)
{
    var productToEdit = (from p in entities.Products
                         where p.ProductId == id
                         select p).First();
    return View(productToEdit);
}

[AcceptVerbs(HttpVerbs.Post)]
public ActionResult Edit(Product productToEdit)
{
    try
    {
        var originalProduct = (from p in entities.Products
                               where p.ProductId == productToEdit.ProductId
                               select p).First();
        if (!ModelState.IsValid)
        {
            return View(originalProduct);
        }

        entities.ApplyCurrentValues(originalProduct.EntityKey.EntitySetName,
                                    productToEdit);
        entities.SaveChanges();
        return RedirectToAction("Index");
    }
    catch
    {
        return View();
    }
}
```

代码片段 PCSMMVCMagicShop/Controllers/ProductsController.cs

这次，两个 Edit() 方法重载都需要实现。第一个从 ID 值获取 Product 项目，第二个使用标准 ADO.NET 实体框架代码更新项目。

请注意，这次您需要在第二个 Create() 重载中使用产品 ID，因此您不能像在详细信息和创建视图中所做的那样，直接删除编辑视图中 ProductID 字段的自动生成 HTML。相反，为了防止其被编辑，您可以按以下方式将其作为隐藏字段包含：

```
<fieldset>
    <legend>Fields</legend>
    <%= Html.Hidden("ProductID", Model.ProductID) %>
</fieldset>
```

代码片段 PCSMMVCMagicShop/Views/Products/Edit.aspx

这确保它将被正确传递到操作方法。

## 进一步开发

与动态数据网站一样，本章仅对 ASP.NET MVC 进行了简要介绍。还有许多值得深入了解的内容，包括：

- 添加您自己的操作
- 自定义操作返回类型
- 单元测试控制器
- 自定义 HTML 辅助方法

还有更多内容。如果您有兴趣了解更多，首先应该访问 ASP.NET MVC 网站 http://asp.net/mvc，该网站包含教程、示例以及您深入了解这项激动人心的新技术所需的一切。互联网上还有许多其他优秀资源，包括 Scott Guthrie 的博客 http://weblogs.asp.net/scottgu/。Scott 还与 ASP.NET MVC 专家作者 Rob Conery、Scott Hanselman 和 Phil Haack 合著了一本面向 Wrox 出版社的优秀书籍《Professional ASP.NET MVC 1.0》（ISBN: 0470384611）。虽然这本书仅涵盖 ASP.NET MVC 1.0 版本，但值得一读，并且我预计 ASP.NET MVC 2 的更新版本将在不久的将来推出。

## 摘要

在本章中，您通过了解语言和基于该框架构建的工具的一些最新添加，完成了对 ASP.NET 的全面考察，这些添加使其成为 Web 开发的一种激动人心的方式。

您首先了解了路由如何使实现友好 URL 变得更加容易，以及如何控制路由以按您想要的方式精确调整 URL 映射。

接下来，您了解了如何创建动态数据网站，以便将您的数据与强大的前端 ASP.NET UI 无缝集成。此技术默认提供大量代码，有时感觉您的网站会自行编写。您了解了动态数据网站如何同时支持两种不同的数据访问方法（LINQ to SQL 和 ADO.NET 实体框架），以及如何自定义脚手架以使网站按您想要的方式工作。

