

## 名为 Site.Master 的母版页的起始代码

```
<%@ Master Language="C#" AutoEventWireup="true" CodeBehind="Site.master.cs" Inherits="Ch09Cart.Site" %>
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

## 向 Site.Master 页添加内容后的 form 元素

```
<form id="form1" runat="server">
    <header><img src="Images/banner.jpg" /></header>
    <aside>
        <nav>
            <asp:HyperLink runat="server" NavigateUrl="~/Home.aspx">
                Home</asp:HyperLink>
            <asp:HyperLink runat="server" NavigateUrl="~/Cart.aspx">
                Cart</asp:HyperLink>
        </nav>
    </aside>
    <main>
        <h1>Welcome to my website!</h1>
        <asp:ContentPlaceHolder ID="mainPlaceholder" runat="server">
        </asp:ContentPlaceHolder>
    </main>
    <footer>
        <asp:ContentPlaceHolder ID="footerPlaceholder" runat="server">
        </asp:ContentPlaceHolder>
    </footer>
</form>
```

## 如何将母版页添加到项目中

- 在解决方案资源管理器中右键单击项目，然后选择“添加”→“Web 窗体母版页”，在弹出的对话框中为页面输入名称，然后单击“确定”。

## 说明

- 新母版页最初包含两个内容占位符控件，但你可以添加更多。
- 你在母版页中内容占位符之外添加的元素，将自动出现在使用该母版页的每个内容页上。

## 如何使用 ClientIDMode 属性

图 9-3 显示了 Cart 页在更新为使用母版页后的两个版本。由于 Cart 页的大部分格式都使用 Bootstrap 类，因此两个版本几乎相同。不过，如果你仔细观察，会发现两个版本中列表框的高度不同。此外，页面底部标签的字体颜色和粗细也不同。这是因为指定列表框最小高度和标签字体的 CSS 规则集正在应用于第二个版本，但未应用于第一个版本。

要理解发生这种情况的原因，你需要知道 ASP.NET 如何创建客户端 ID。当 ASP.NET 将 HTML 呈现到浏览器时，这就是它分配给 HTML 元素的 id 属性。如你所见，ASP.NET 通常将服务器控件的 ID 属性用作客户端 ID。例如，ID 为“lstCart”的列表框将呈现为 id 为“lstCart”的 select 元素。

但是，如果将服务器控件放在父控件（例如 ContentPlaceHolder 控件）内部，ASP.NET 会使用父控件的 ID 和服务器控件的 ID 组合来创建客户端 ID。你可以看到，如果你的 CSS 期望 id 为“lstCart”，但 ASP.NET 生成的 id 为“mainPlaceHolder_lstCart”，这可能会成为问题。图中正是这种情况。

好消息是，你可以通过使用页面或控件的 ClientIDMode 属性来控制客户端 ID 的创建方式。图中的表格显示了该属性的可用值，代码示例显示了在使用每种模式时，为 ID 为“lstCart”的控件创建的客户端 ID。

页面的 ClientIDMode 默认值为 Predictable。然后，由于所有控件的默认值为 Inherit，它们的模式也将是 Predictable。这种模式被称为 Predictable，因为你可以根据父控件和服务器控件的 ID 预测 ASP.NET 将生成的客户端 ID。例如，ID 为 lstCart 的控件位于 ID 为 mainPlaceHolder 的占位符中，最终将获得客户端 ID mainPlaceHolder_lstCart。

如果你是从头开始构建 Web 应用程序，可能希望保持这些设置不变，并在为页面编写 CSS 和 JavaScript 代码时使用生成的客户端 ID。但是，如果你正在将现有页面转换为使用母版页，并且已经为它们编写了 CSS，则可能希望将页面的 ClientIDMode 属性更改为 Static。或者，如果你正在转换一个旧应用程序，其 CSS 期望 ASP.NET 生成的客户端 ID，则可能希望将 ClientIDMode 更改为 AutoID。如果你不想更改整个页面的 ClientIDMode，可以更改母版页上单个内容占位符或添加到内容页的单个控件的 ClientIDMode。

## ClientIDMode 属性设置为 Predictable 和 Static 的页面

![](img/5cb033197cf93d63092d2de16fc45438_336_0.png)

## ClientIDMode 属性的值

| 值 | 说明 |
|---|---|
| Predictable | 客户端 ID 是父容器名称加上服务器控件名称。这是页面的默认值。（对于生成多行的数据绑定父控件，控件的 ClientIDRowSuffix 属性值会添加到子控件 id 的末尾。如果此属性为空，则添加一个序列号。） |
| Static | 客户端 ID 与服务器控件 ID 相同。这可能导致 id 冲突，例如当页面上有多个相同用户控件的实例时。 |
| AutoID | 客户端 ID 基于 4.0 之前版本的 ASP.NET 约定。 |
| Inherit | 控件继承父级的 ClientIDMode。这是控件的默认值。 |

## ID 为 mainPlaceHolder 的内容占位符内 ID 为 lstCart 的列表框生成的 HTML

### 当 ClientIDMode 为 Predictable 时

```
<select name="ctl100$mainPlaceHolder$lstCart"
id="mainPlaceHolder_lstCart">...</select>
```

### 当 ClientIDMode 为 Static 时

```
<select name="ctl100$mainPlaceHolder$lstCart"
id="lstCart">...</select>
```

### 当 ClientIDMode 为 AutoID 时

```
<select name="ctl100$mainPlaceHolder$lstCart"
id="ctl100_mainPlaceHolder_lstCart">...</select>
```

### 说明

- 客户端 ID 是将为控件生成的 HTML id 属性的值。
- 页面或控件的 ClientIDMode 属性决定了如何生成客户端 ID。这会影响你在页面的 CSS 或 JavaScript 中使用的 ID 选择器。

## 如何创建和开发内容页

创建母版页后，你可以为母版页创建和开发内容页。以下主题将展示如何操作。

## 如何创建内容页

图 9-4 显示了创建内容页的两种方法。请注意，当你使用第一种技术时，会创建一个名为 WebForm1 之类的通用页面。因此，你可能希望改用第二种技术。不过，如果你使用此技术，应该知道，如果你之前没有从“添加新项”对话框中添加过内容页，则“添加”→“带母版页的 Web 窗体”命令将不会在项目的快捷菜单中可用。

图中的代码示例显示了创建名为 Order 的新内容页时生成的代码。尽管 Page 指令包含与常规 ASP.NET 页面相同的信息，但它还包含 MasterPageFile 属性，用于指定你选择的母版页。

不过，与常规 ASP.NET 页面不同，内容页不包含 DOCTYPE 指令或任何结构性 HTML 元素，例如 html、head、body 或 form 元素。这是因为这些元素由母版页提供。相反，内容页为母版页中的每个内容占位符包含一个 ASP.NET Content 控件。在此示例中，由于母版页包含三个占位符，因此内容页包含三个 Content 控件。

如你所见，这些元素的 ContentPlaceHolderID 属性标识它们关联的占位符。然后，你将页面的内容放置在 Content 元素的开始和结束标记之间。请注意，Content 控件的默认 ID 值为 Content1、Content2 和 Content3。不过，大多数时候，你会希望将这些默认值更改为更有意义的名称。

图中还包含将常规页面转换为内容页的过程。如果你在不使用母版页的情况下开始 Web 应用程序，后来决定使用母版页，则需要遵循此过程。不过，不幸的是，Visual Studio 不提供自动执行此操作的方法。因此，你需要手动编辑每个页面，将 MasterPageFile 属性添加到 Page 指令，删除 DOCTYPE 指令和结构性 HTML 元素（html、head、body 和 form），并添加一个或多个 Content 控件。

由于此转换过程容易出错，因此为除最简单的应用程序以外的所有应用程序使用母版页是值得的，即使每个母版页仅包含内容占位符。然后，当你准备为应用程序中的页面提供一致的外观时，可以增强母版页。

顺便说一句，你还可以使用另外两种方法来指定内容页使用哪个母版页。首先，你可以将 masterPageFile 属性添加到 Web.config 文件的 pages 元素中，以指定将应用于所有未指定母版文件的内容页的母版页。其次，你可以在运行时通过设置 MasterPageFile 来指定母版页

