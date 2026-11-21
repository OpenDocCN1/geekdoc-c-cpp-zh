

## 设计视图中带有标题栏、侧边栏和导航栏的母版页

![](img/5851b0288f4f8850a77a096ee3768af3_320_0.png)

## 母版页的起始代码

```
<%@ Master Language="C#" AutoEventWireup="true"
    CodeFile="MasterPage.master.cs" Inherits="MasterPage" %>
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <asp:ContentPlaceHolder id="head" runat="server">
    </asp:ContentPlaceHolder>
</head>
<body>
    <form id="form1" runat="server">
    <div>
        <asp:ContentPlaceHolder id="ContentPlaceHolder1" runat="server">
        </asp:ContentPlaceHolder>
    </div>
    </form>
</body>
</html>
```

## 如何将母版页添加到项目中

- 在解决方案资源管理器中右键单击项目，然后选择“添加”→“母版页”，在出现的对话框中为页面输入名称，然后单击“确定”。

## 说明

- 新母版页最初包含两个内容占位符，但你可以添加更多。
- 你添加到母版页的任何元素都将出现在使用该母版页的每个内容页上，而你在内容占位符内添加的任何元素都可以由内容页显示或覆盖。

## 如何使用 ClientIDMode 属性

图 9-3 显示了更新为使用母版页后的订单页面。尽管订单页面的 CSS 未更改，但格式出了问题。发生了什么？

要理解这一点，你需要知道 ASP.NET 如何创建客户端 ID。这是 ASP.NET 在将 HTML 呈现到浏览器时分配给 HTML 元素的 id 属性。如你所见，ASP.NET 通常使用服务器控件的 ID 属性作为客户端 ID。例如，ID 为“ddlProducts”的下拉列表将呈现为 id 为“ddlProducts”的 select 元素。

但是，如果将服务器控件放在父控件（例如 ContentPlaceHolder 控件）内部，ASP.NET 会使用父控件的 ID 和服务器控件的 ID 组合来创建客户端 ID。你可以看到，如果你的 CSS 期望 id 为“ddlProducts”，但 ASP.NET 生成的 id 为“formPlaceHolder_ddlProducts”，这会带来问题。这正是本图中出现问题的原因。

好消息是，你可以通过使用页面或控件的 ClientIDMode 属性来控制客户端 ID 的创建方式。本图中的表格显示了该属性的可用值，代码示例显示了在使用每种模式时，为 ID 为“ddlProducts”的控件创建的客户端 ID。

页面的 ClientIDMode 默认值为 Predictable。然后，由于所有控件的默认值为 Inherit，它们的模式也将是 Predictable。这种模式被称为 Predictable，是因为你可以根据父控件和服务器控件的 ID 预测 ASP.NET 将生成的客户端 ID。例如，在 ID 为 formPlaceHolder 的占位符中，ID 为 ddlProducts 的控件最终将具有客户端 ID formPlaceHolder_ddlProducts。

如果你是从头开始构建网站，可能希望保持这些设置不变，并在为页面编写 CSS 和 JavaScript 代码时使用生成的客户端 ID。但是，如果你正在将现有页面转换为使用母版页，并且已经为它们编写了 CSS，则可能希望将页面的 ClientIDMode 属性更改为 Static。或者，如果你正在转换一个旧应用程序，其 CSS 期望 ASP.NET 生成的客户端 ID，则可能希望将 ClientIDMode 更改为 AutoID。如果你不想更改整个页面的 ClientIDMode，可以为内容占位符或添加到内容页的控件更改它。

## ClientIDMode 为 Predictable 且 CSS 出错的页面

![](img/5851b0288f4f8850a77a096ee3768af3_322_0.png)

## ClientIDMode 属性的值

| 值 | 说明 |
|---|---|
| Predictable | 客户端 ID 是父容器名称加上服务器控件名称。这是页面的默认值。（对于生成多行的数据绑定父控件，控件的 ClientIDRowSuffix 属性值将添加到子控件 id 的末尾。如果此属性为空，则添加一个序列号。） |
| Static | 客户端 ID 与服务器控件 ID 相同。这可能导致 id 冲突，例如页面上有多个相同用户控件实例时。 |
| AutoID | 客户端 ID 基于 4.0 之前版本的 ASP.NET 约定。 |
| Inherit | 控件继承父级的 ClientIDMode。这是控件的默认值。 |

## 在 ID 为 formPlaceHolder 的占位符中，ID 为 ddlProducts 的下拉列表生成的 select 元素

当 ClientIDMode 为 Predictable 时

```
<select name="ctl00$formPlaceHolder$ddlProducts"
id="formPlaceHolder_ddlProducts">...</select>
```

当 ClientIDMode 为 Static 时

```
<select name="ctl00$formPlaceHolder$ddlProducts"
id="ddlProducts">...</select>
```

当 ClientIDMode 为 AutoID 时

```
<select name="ctl00$formPlaceHolder$ddlProducts"
id="ctl00_formPlaceHolder_ddlProducts">...</select>
```

## 说明

- 客户端 ID 是将为控件生成的 HTML id 属性的值。
- 页面或单个控件的 ClientIDMode 属性决定了控件的客户端 ID 将如何生成。这会影响你在页面 CSS 中使用的 ID 选择器。

## 如何创建和开发内容页

创建母版页后，你可以为母版页创建和开发内容页。以下主题展示了如何操作。

### 如何创建内容页

图 9-4 展示了如何创建内容页。要创建 Default.aspx 内容页，可以使用第一个过程。不过，对于大多数页面，你将使用与创建常规页面相同的过程来创建内容页，但还需要选中“选择母版页”复选框。然后，你可以从显示的“选择母版页”对话框中选择要为内容页使用的母版页。

本图中的 Visual Studio 示例显示了创建名为 Order 的新内容页时生成的代码。尽管 Page 指令包含与常规 ASP.NET 页面相同的信息，但它还包含一个 MasterPageFile 属性，用于指定你选择的母版页。

不过，与常规 ASP.NET 页面不同，内容页不包含 DOCTYPE 指令或任何结构性 HTML 元素，例如 html、head、body 或 form 元素。这是因为这些元素由母版页提供。相反，内容页为母版页中的每个内容占位符包含一个 ASP.NET Content 元素。在此示例中，由于母版页包含两个占位符，因此内容页包含两个 Content 元素。

如你所见，这些元素的 ContentPlaceHolderID 属性标识它们关联的占位符。然后，你将页面的内容放在 Content 元素的开始和结束标记之间。

本图还包含将常规页面转换为内容页的过程。如果你最初未使用母版页创建常规网站，后来决定使用母版页，则需要遵循此过程。不幸的是，Visual Studio 不提供自动执行此操作的方法。因此，你需要手动编辑每个页面，将 MasterPageFile 属性添加到 Page 指令，删除 DOCTYPE 指令和结构性 HTML 元素（html、head、body 和 form），并添加一个或多个 Content 元素。

由于此转换过程容易出错，因此为除最简单的应用程序以外的所有应用程序使用母版页是值得的，即使每个母版页仅包含内容占位符。然后，当你准备为应用程序中的页面提供一致的外观时，可以增强母版页。

顺便说一句，你还可以使用另外两种方法来指定内容页使用的母版页。首先，你可以在 web.config 文件的 pages 元素中添加 masterPageFile 属性，以指定适用于所有未指定母版文件的内容页的母版页。其次，你可以通过在 Page_PreInit 方法中设置页面的 MasterPageFile 属性来在运行时指定母版页。但是请注意，Web 窗体设计器不支持这两种技术，因此你无法在设计视图中查看或编辑内容页。

